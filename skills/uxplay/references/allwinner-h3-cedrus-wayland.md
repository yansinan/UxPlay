# UxPlay 在 Allwinner H3（cedrus 硬解）上的落地与排错

> 实测环境：Banana Pi M2 Zero / Allwinner H3（4×A7@1.2GHz, 512MB）/ Armbian 26.11 Debian 13 / 内核 6.18.64 / UxPlay 1.71 / GStreamer 1.26.2 / sway 1.10（wlroots 0.18）/ Philips 220SW 1680×1050
> 官方文档：https://github.com/FDH2/UxPlay README「Possibility for using hardware-accelerated h264 decoding」与 Troubleshooting §2/§3/§4

## 结论速查

| 问题 | 答案 |
|---|---|
| H3 能跑 UxPlay 吗 | 能。1080p30 镜像端到端 **1.0× 实时**（15s 素材 15.001s 播完） |
| 用什么解码器 | `v4l2slh264dec`（V4L2 **stateless**），不是 `v4l2h264dec` |
| 用什么 sink | `waylandsink`（在合成器里）；**`kmssink` 不可用** |
| `-vc` 能省吗 | **不能**。cedrus 输出 DMABuf/tiled，`-vc identity` 或直连 sink 必失败 |
| 需要桌面环境吗 | 需要。sway（或 cage）+ **seatd** |
| 音频能开吗 | 看显示器 ELD。ELD 无效时必须 `-as 0`，否则整条管线一起崩 |

最终命令：

```bash
uxplay -n <name> -nh -vd v4l2slh264dec -vs waylandsink -as 0 -s 1920x1080@30 -fps 30 -FPSdata
```

---

## 一、官方文档没写清楚的两处（必须知道的补充）

### 1. stateless 解码器名字官方没列

官方 README 的 `-vd` 只列了 stateful 的 `v4l2h264dec`（Raspberry Pi 的 bcm2835-codec 路线）。**主线内核**的 V4L2 解码驱动是 **stateless** 的，元素名不同：

| 驱动 | SoC 举例 | 解码元素 |
|---|---|---|
| `bcm2835-codec`（树莓派厂商模块，非主线） | Pi 4B 及更早 | `v4l2h264dec`（stateful） |
| `cedrus`（主线） | Allwinner H3/H5/A64 | **`v4l2slh264dec`** |
| `rkvdec` / `venus`（主线） | Rockchip / Qualcomm | `v4l2slh264dec` 系列 |

判别方法：看 `/sys/class/video4linux/video0/name` 和 `v4l2-ctl --list-formats-out`。cedrus 报的是 `S264`（H.264 Parsed Slice）—— 带 `S` 前缀的 slice 格式就是 stateless。

### 2. 官方 Troubleshooting §3 说「mirroring started 但没画面 → GStreamer 插件问题」

这句话是对的，但**没说怎么定位是哪一个环节**。下面给出可复现的判据链。

---

## 二、验证链（必须按顺序，每步都有硬判据）

> 原则：**先证明每一段管线单独成立，再怀疑 UxPlay 或客户端。** 跳过这步就会把 sink 的问题误判成「AirPlay 连不上」。

### Step 0：确认「UxPlay 到底有没有起来」

```bash
sudo journalctl -u <unit> | grep -E 'Initialized server socket|Begin streaming'
sudo ss -tlnp | grep uxplay        # 必须有监听端口
```

判据：

- **有 `Initialized server socket(s)` 但 `ss` 里没有 uxplay 端口** → 管线在启动阶段就被 sink 卡住（我们踩过：kmssink 让 UxPlay 卡在 preroll）。这**不是**防火墙、不是客户端问题。
- 有 `Initialized server socket(s)` + 有端口 + 客户端能连 → 才进入 Step 1。
- 官方 §2 说的「卡在 Initialized 且客户端连不上」= 防火墙，那是**另一种**情况，别混。

### Step 1：解码元素对「服务运行身份」是否可见

```bash
# 关键：用 uxplay 实际运行的那个用户跑，不要用 root
gst-inspect-1.0 v4l2slh264dec | head -3
```

判据：

- **root 下 YES、普通用户下 no** → 该用户不在 `video` 组。`/dev/video0` 是 `root:video 660`，无权限时 GStreamer **不会注册**这个元素（不是运行时报错，是元素根本不存在）。
- 修法：`sudo usermod -aG video <user>`，服务里加 `SupplementaryGroups=video`。
- **加组后仍然是 no** → 清注册表缓存：`rm -rf ~/.cache/gstreamer-1.0`。插件加载失败会被缓存住，加组不会自动失效。

### Step 2：纯解码上限（判断算力余量）

```bash
sg video -c "gst-launch-1.0 -e filesrc location=clip1080.mp4 ! qtdemux ! h264parse ! v4l2slh264dec ! fakesink sync=false"
```

判据：`<素材时长> / <实际耗时>` = 余量倍数。H3 实测 **3.0×**（15s 素材 4.98s）。余量 < 1.5× 就不要指望 1080p。

### Step 3：解码 → 目标 sink 的实时性（最关键的一步）

```bash
# 不加 sync=false，就是按实时节拍播；耗时 ≈ 素材时长才算真能实时
sg video -c "XDG_RUNTIME_DIR=/run/user/1000 WAYLAND_DISPLAY=wayland-1 \
  gst-launch-1.0 -e filesrc location=clip1080.mp4 ! qtdemux ! h264parse \
  ! v4l2slh264dec ! videoconvert ! waylandsink"
```

判据：**EOS 耗时 ≈ 素材时长 = 1.0× 实时（合格）**；明显更长 = 掉了帧。

H3 实测：`15.001s / 15s` ✅。注意这一步**必须带 `videoconvert`**，原因见坑 3。

### Step 4：mDNS 与服务名

```bash
avahi-browse -rt _airplay._tcp | grep -A5 <name>
```

判据：能看到 `model=AppleTV3,2`、`deviceid=`、`port=`。看不到先查 `avahi-daemon` 是否 running。

### Step 5：客户端连上后的日志判读

```bash
sudo journalctl -u <unit> -f | grep -iE 'Begin streaming|GStreamer error|raop_rtp_mirror'
```

| 日志 | 含义 |
|---|---|
| `Begin streaming to GStreamer video pipeline` 后跟 `negotiation problem` | 解码器与 sink 的 caps 谈不成 → 尺寸/格式/内存类型三者之一 |
| `not-negotiated (-4)` + `DMABuf caps negotiated without the mandatory support of VideoMeta` | 解码器选了 DMABuf 输出，下游不认 → 见坑 3 |
| `Failed to set pipeline to PAUSED` | sink 拿不到显示面（没显示器 / 模式未启用 / 抢不到 DRM master） |
| `failed to configure video mode` | kmssink 设不了模式（H3 sun4i-drm 上必然） |

---

## 三、六个真实坑（现象 → 根因 → 修法）

### 坑 1：`/dev/video0` 权限导致解码元素「不存在」

- 现象：`gst-inspect-1.0 v4l2slh264dec` 在 root 下 YES，在服务用户下 `no such element`
- 根因：无 `/dev/video0` 读权限时 GStreamer 静默跳过该元素注册
- 修法：`usermod -aG video <user>` + 清 `~/.cache/gstreamer-1.0`

### 坑 2：注册表缓存把「加载失败」固化

- 现象：已经加进 video 组，元素依然不存在
- 根因：`registry.*.bin` 缓存了失败结果
- 修法：`rm -rf ~/.cache/gstreamer-1.0`（root 的也要清：`/root/.cache/gstreamer-1.0`）

### 坑 3：cedrus 的 DMABuf/tiled 输出与 `videoconvert` 的冲突（本案例核心）

- 现象 A（默认协商）：`not-negotiated`，伴随 `DMABuf caps negotiated without the mandatory support of VideoMeta`
- 现象 B（`-vc identity` 或解码器直连 sink）：`Failed to set pipeline to PAUSED`
- 根因：cedrus src pad 同时提供 `video/x-raw(memory:DMABuf,format=DMA_DRM)` 和 `NV12/I420`，**实际出的是 `NV12_32L32` tiled 布局**；`videoconvert` 不支持 VideoMeta（现象 A），而 sink 不认 tiled（现象 B）
- 修法：**保留默认 `-vc videoconvert`**，让它在解码器与 sink 之间做一次 layout 转换
- 代价必须实测：`videoconvert` 在 A7 上**不是 passthrough**。强制 `NV12 → videoconvert → NV12 → fakesink` 会掉到 **0.38× 实时**（39.5s/15s），但因为 sink 端本来就是 NV12，实际链路仍是 1.0× 实时。**只验证「能出画面」不够，必须验证「1.0× 实时」。**

### 坑 4：`kmssink` 在 sun4i-drm 上完全不可用

- 现象：`drmModeSetPlane failed: Permission denied (13)`；连 `videotestsrc ! kmssink` 都驱动不了
- 根因：fbcon / drm_fbdev 持有 DRM master，kmssink 抢不到；`force-modesetting=true` 也救不了；解绑 fbcon 后仍失败
- 附带：**这个版本的 kmssink 没有 `device` 属性**——传 `-vs "kmssink device=/dev/dri/card0"` 会让 UxPlay 直接 abort（`status=5/TRAP`，`no property "device"`），systemd 里表现为无限重启循环
- 修法：改用合成器 + `waylandsink`

### 坑 5：HDMI 热插拔后输出不启用

- 现象：连接器 `connected`，但 `enabled=disabled`、`mode` 空；sink 无显示面
- 根因：mainline `drm_fbdev` 只在启动时配模式，后插的显示器没人点屏；`modetest` 手动设的模式在其退出后即被重置（丢 DRM master）
- 修法：**开机时就把显示器插好**。顺带：同一环境下 `dmesg` 可能出现 `HDMI: Unknown ELD version 0`，意味着该显示器音频不可用

### 坑 6：sway 作为 systemd 服务起不来

- 现象：`libseat/seatd` 报 `Could not open tty`、`Timeout waiting session to become active`、`failed to add drm backend`
- 根因：无登录会话的进程没有 VT，libseat 的 builtin 后端搞不定
- 修法：

```bash
sudo apt install seatd && sudo systemctl enable --now seatd
sudo usermod -aG _seatd <user>      # Debian 组名是 _seatd
```

---

## 四、最终配置（可直接复用；把 <...> 换掉）

`~/.config/sway/config`：

```ini
output * bg #000000 solid_color
default_border none
xwayland disable
for_window [app_id=".*"] fullscreen enable

# -as 0：显示器 ELD 无效时先隔离视频；确认音频可用后换 -as "alsasink device=hw:0,0"
exec uxplay -n <name> -nh -vd v4l2slh264dec -vs waylandsink -as 0 -s 1920x1080@30 -fps 30 -FPSdata
```

`/etc/systemd/system/sway-kiosk.service`：

```ini
[Unit]
Description=Sway kiosk running UxPlay
After=network-online.target avahi-daemon.service seatd.service
Wants=network-online.target avahi-daemon.service
Conflicts=getty@tty1.service

[Service]
Type=simple
User=<user>
SupplementaryGroups=video render input
Environment=XDG_RUNTIME_DIR=/run/user/1000
Environment=XDG_SESSION_TYPE=wayland
Environment=WLR_BACKENDS=drm
Environment=WLR_LIBINPUT_NO_DEVICES=1
Environment=WLR_RENDERER=gles2
ExecStart=/usr/bin/sway -c /home/<user>/.config/sway/config
Restart=always
RestartSec=5
TTYPath=/dev/tty1
TTYReset=yes
TTYVHangup=yes
StandardInput=tty

[Install]
WantedBy=multi-user.target
```

前置：`mkdir -p /run/user/1000 && chown <uid>:<gid> /run/user/1000 && chmod 700 /run/user/1000`。

---

## 五、H3 实测数据（同代 A7 板子的预期值）

| 项目 | 数值 |
|---|---|
| 纯解码（fakesink, sync=false） | 4.98s / 15s = **3.0× 实时** |
| 软解（avdec_h264） | 15.24s / 15s = **0.98×**（正好卡死，印证硬解必需） |
| 解码→videoconvert→waylandsink（实时节拍） | 15.001s / 15s = **1.0×** ✅ |
| 强制 NV12→videoconvert→NV12 | 39.5s / 15s = 0.38×（转换非 passthrough） |
| 内存占用 | sway 61MB + uxplay 14MB，系统总用 123MB / 452MB |
| Wi-Fi 收入带宽（2.4G 1×1） | 2.73 MB/s ≈ 21.8 Mbps |
| 温度 | 72℃ |

带宽判据：镜像码率 4–8 Mbps（1080p30），实测收入 21.8 Mbps → **余量约 2.7 倍**。余量不足 2 倍就降到 `-s 1280x720@30`。

---

## 六、分辨率档位怎么定

- `-s` 只是**请求**，客户端不一定遵守（官方 README 也这么写）
- 显示器原生分辨率低于请求值时：`kmssink` 无缩放能力会直接失败；合成器路线由 GPU 缩放（lima/Mali400 可接受）
- H3 的 HDMI 是 HDMI 1.4 → 芯片上限 4K30，但 1080p 已吃掉 1/3 算力（3× 余量），4K 是 4 倍像素 → 推算 0.75× 实时，**跑不动**。板子上的甜点是 1080p30