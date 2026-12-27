# yansinan/UxPlay fork

Maintained fork of [FDH2/UxPlay](https://github.com/FDH2/UxPlay) for our hosts
(10moons TV box, x1tablet, helix).

## Branches

- `stable/1.73.7-dnssd`: upstream `v1.73.7` + DNS-SD socket servicing backport
  (fixes the D-Bus backlog / service registration loss, upstream issue #586).
- `master`: mirrors upstream `master` plus this fork's `FORK.md` and `skills/uxplay`.

## 1.73.7 DNS-SD / D-Bus fix

UxPlay 1.73.7 built with Avahi's compat `libdns_sd` never called
`DNSServiceProcessResult()` on the sockets returned by `DNSServiceRegister()`.
The system `dbus-daemon` therefore kept queueing `NameOwnerChanged` and other
signals on UxPlay's two D-Bus connections until the queue filled (observed
212992/212992 bytes, ~52 KB unread on the peer) and the service registration
was eventually lost: the UxPlay process stayed alive but clients no longer saw
it. This is the same bug fixed upstream after 1.73.7 in commits
`1c06bcb` / `e017675`.

Our backport:

- `lib/dnssd.c` / `lib/dnssd.h`: add `dnssd_get_service_fd()` and
  `dnssd_process_service()`, and register a dummy registration callback.
- `uxplay.cpp`: in `main_loop()` add `g_unix_fd_add()` watches for the RAOP and
  AirPlay DNS-SD sockets, calling `dnssd_process_service()` when readable, and
  remove them when the loop exits.

### Build (Debian 13)

```bash
git clone -b stable/1.73.7-dnssd https://github.com/yansinan/UxPlay.git
cd UxPlay
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DNO_MARCH_NATIVE=ON
cmake --build build -j2
sudo install -m0755 build/uxplay /usr/local/bin/uxplay
```

Build packages used on 10moons: `cmake g++ pkg-config libgstreamer1.0-dev
libgstreamer-plugins-base1.0-dev libplist-dev libavahi-compat-libdnssd-dev
libdbus-1-dev libx11-dev`.

### Deployment

- `/usr/bin/uxplay` (Debian package) is left untouched.
- 10moons: `~/uxplay-loop.sh` launches `/usr/local/bin/uxplay`.
- helix: `~/Scripts/uxplay-watchdog.sh` launches `/usr/local/bin/uxplay`.
- x1tablet: `~/Scripts/uxplay-watchdog.sh` launches `~/.local/bin/uxplay`
  (its `/usr/local/bin` is not writable by dr).

### Verification

1. `curl -H 'CSeq: 1' http://<host>:<port>/server-info` returns 200.
2. Another LAN host sees the `_airplay._tcp` / `_raop._tcp` mDNS services.
3. After `for i in $(seq 1 40); do busctl --system list >/dev/null; done`,
   `ss -xap | grep uxplay` shows zero queue on every unix socket.
4. Simulating a 15 s client feedback timeout (which triggers `reset_httpd`)
   leaves the process alive, mDNS visible, and HTTP working.

## Skill copy

The LiteLLM MCP `uxplay` skill is vendored at `skills/uxplay/` in this repo.
The canonical copy served by LiteLLM MCP remains `yansinan/mcpSway`.
