## What's changed in Wireguard Client App v0.5.0

### ⬆️ Dependency updates

- **Base image**: `hassio-addons/base` 21.0.8 → **21.1.0**, aligned with the official WireGuard app. It brings Alpine **3.24.4**, OpenSSL **3.5.9**, musl 1.2.6-r3, curl 8.23.0, tzdata 2026f and bashio **0.20.0**.
- WireGuard tools, iptables, openresolv and socat are unchanged.

### 🔒 Home Assistant capability reduction

- Verified that the app works without the `NET_RAW`, `MKNOD`, `AUDIT_WRITE` and `SETFCAP` capabilities that the Supervisor will stop granting by default (see the [Home Assistant announcement](https://contributors.home-assistant.io/blog/2026/11/06/apps-fewer-default-capabilities/)). The tunnel, the `post_up` iptables rules, DNS, `ping` (used by `/test` and failover) and the API all work with only `NET_ADMIN` and `/dev/net/tun`. No configuration change is needed.

### 🤝 Contributing

- New **Using AI tools** policy in `CONTRIBUTING.md`: AI assistants and coding agents are welcome, but the author of a change is fully responsible for it, must test it, and must not add AI signatures (`Co-Authored-By`, session links, "Generated with ...") to commits or pull requests.
- New pull request template with a short checklist.

## What's changed in Wireguard Client App v0.4.1

### 🐛 Bug Fixes

- **WireGuard status flooding the log**: the status service printed the full `wg show` output every ~30 seconds, because it exited after each run and was restarted by the supervisor. The service now stays running, and the status is logged according to `log_level`:

  | `log_level` | WireGuard status in the log |
  | --- | --- |
  | `trace`, `debug` | Once after 30 seconds, then **every 30 seconds** |
  | `info` (default) | **Once**, 30 seconds after startup |
  | `notice` and above | Never |

  With the default configuration, the log now shows the tunnel status only once at startup instead of filling up over time. To get the periodic status back (e.g. while troubleshooting), set `log_level: debug`.

### 📚 Documentation

- New **Configuration options** reference covering every option, including `api_bind`, `log_level`, `peers[].ping_ip` and the DNS behaviour.
- New **Logging** section: how `log_level` works, when the WireGuard status is printed, and how to read the iptables backend line logged at startup.
- Updated the `GET /test` description, plus a new "VPN health" binary sensor example in `API.md`.
- README: new known issue for `can't initialize iptables table 'nat'` (#62), the v0.4.0 breaking change, and fixed links and badges.
- Updated the **Local Development** section for the new devcontainer.

## What's changed in Wireguard Client App v0.4.0

### 🔥 Major Changes

#### 🐳 New Docker image

The add-on is now built on a completely refreshed image:

- **Base image**: `hassio-addons/base` 18.1.4 → **21.0.8** (Alpine 3.22 → **Alpine 3.24.2**, s6-overlay 3.2.3.2, bashio 0.19.0).
- **Pinned packages**: `iptables` **1.8.13 (nf_tables backend)**, `wireguard-tools` 1.0.20260223, `openresolv` 3.17.4, `socat` 1.8.1.3.
- **Security**: all HIGH/CRITICAL vulnerabilities reported on the Alpine packages of the previous image (OpenSSL, c-ares, jq, ...) are fixed.
- **Built with the new Home Assistant toolchain**: images are built with the new `home-assistant/builder` actions on native amd64/aarch64 runners.

Existing `post_up` / `post_down` iptables rules keep working unchanged: they now run on the nftables backend, which is what recent Home Assistant OS kernels provide.

#### ⚠️ Breaking Change: `GET /test`

`/test` now returns `error` when the ping target is unreachable. If a ping target is available and does not answer, `result` is now `error` (with `"ping": "failed"`) even when the handshake is recent. Every call runs a fresh check, so `result` returns to `success` as soon as the target is reachable again. Automations that only check `result == "success"` will now detect an unreachable target.

### 🐛 Bug Fixes

- **`/test` always reported "no recent handshake"**: it was reading the interface line instead of the peer line. It now uses the most recent peer handshake.
- **`/test` pinged a network address** (e.g. `10.6.0.0`): the ping target is now the `ping_ip` of the active peer, then `failover.ping_ip`, then a `/32` allowed IP. Network addresses are never pinged. New `ping` (`ok|failed|skipped`) and `ping_target` fields.
- **DNS with the new openresolv**: when `dns` is set, the tunnel could not start because `resolvconf` refused to update `/etc/resolv.conf` ("signature mismatch"). The system DNS is now kept as a base configuration and restored whenever the tunnel is down, so peer endpoints with a hostname (e.g. DuckDNS) remain resolvable during a failover switch.

### 🔒 Security

- `wg0.conf`, which contains the private key, is now created with `600` permissions.

### ⚡ Improvements

- **Faster API**: the request handler has been rewritten in plain bash, making `/status` about 5x faster with exactly the same response format.
- **Diagnostics**: the iptables version and backend are logged at startup, with a warning if the legacy backend is in use (see #62).
- **Failover**: per-peer `ping_ip` values are read once at startup.

### 🛠️ Development

- CI migrated to the new `home-assistant/builder` actions (the legacy action has been retired), with linting (add-on linter, hadolint, shellcheck, yamllint) and Renovate for dependency updates.
- Devcontainer updated to `ghcr.io/home-assistant/devcontainer:5-apps`.

## What's changed in Wireguard Client App v0.3.2

### 🔒 Security Enhancements

- **Configurable API Bind IP Address (#63)**: Added a new `api_bind` configuration option (`api_bind: "127.0.0.1"`) to control which network interface the unified API listens on. By default, the API now binds to `127.0.0.1` (localhost only) to prevent unauthenticated access across host interfaces when `host_network: true` is enabled. Users requiring LAN or external network access can set `api_bind: "0.0.0.0"`.

## What's changed in Wireguard Client App v0.3.1

### 🐛 Bug Fixes

- **Fixed s6 service restart loop**: Replaced `exit 0` with `exec sleep infinity` in background service scripts when services (Failover watchdog or Unified API) are disabled. This prevents `s6-overlay` from continuously restarting disabled services and flooding system logs every second.

## What's changed in Wireguard Client App v0.3.0

### 🚀 Major Enhancements

- **Automatic Multi-Peer Failover**:
  Added support for multi-peer/multi-server failover. If the active connection goes down, a background watchdog daemon automatically fails over to a backup peer, avoiding cryptokey routing conflicts by only activating the `AllowedIPs` of the currently active peer.
- **Per-Peer Ping IP Support**:
  Added support for specifying a dedicated `ping_ip` per peer (`peers[].ping_ip`) to accurately verify connection health for each specific peer network, with fallback to the global `failover.ping_ip`.
- **Preemption & Auto-Revert**:
  The watchdog periodically attempts to revert back to the primary peer once the connection recovers.

## What's changed in Wireguard Client App v0.2.10

### 🚀 Enhancements

- **Optional Endpoint for Roaming Peers (#60)**:
  Changed the `endpoint` configuration type to optional (`str?`) to natively support inbound connections from dynamic or roaming clients. Now, clients like mobile devices can connect to the app dynamically (without specifying their endpoint IP proactively) when a fixed `listen-port` is configured via `post_up`.

## What's changed in Wireguard Client App (or add-on 🥸) v0.2.9

### 🐛 Bug Fixes & Improvements

- **Workaround for HIBP check (#58)**:
  Changed the `private_key` configuration type from `password` to `str`. This prevents the addon from failing to start or save configuration when the Home Assistant Supervisor cannot reach the "Have I Been Pwned" (HIBP) service (due to network issues, firewalls, or outages). This change ensures the addon is robust and reliable even in offline or restricted network environments.
  _(Thanks to @negaft for the contribution! in https://github.com/bigmoby/addon-wireguard-client/pull/58)_

### 📚 Documentation

- **English Documentation**: Translated the WireGuard server setup guide (for add-on testing purpose only!) ([wireguard-server/README.md](cci:7://file:///Users/bigmoby/Documents/HomeAssistant/addon-wireguard-client/wireguard-server/README.md:0:0-0:0)) and script outputs to English for better accessibility.
- **Git Security**: Updated [.gitignore](cci:7://file:///Users/bigmoby/Documents/HomeAssistant/addon-wireguard-client/.gitignore:0:0-0:0) to safely track WireGuard server helper scripts while strictly excluding sensitive configuration files (private keys).

## What's changed in Wireguard Client Add-on v0.2.8

### 🐛 Fixes

- **Fixed critical API bug**: Resolved double JSON serialization issue where `peers` field was returned as a string instead of a JSON array. This was causing template errors in Home Assistant sensors (`Template variable warning: 'str object' has no attribute 'peer_1'`). The API now correctly returns `peers` as a proper JSON array.

- **Fixed Jinja2 templates**: Corrected Home Assistant sensor templates to properly access `peers[0]` instead of `peers.peer_1`, ensuring compatibility with the array structure.

- **Fixed API response format**: `latest_handshake` now correctly returns `"Never"` (as a string) when no handshake has occurred, instead of an empty string, making template handling more reliable.

### ⚠️ Known Issues

- **Port configuration after update**: If you upgraded from v0.2.6 or earlier and the API port is not working, you may need to restore default network settings in the add-on configuration. This is a migration issue where the port configuration doesn't automatically update during the upgrade process. See v0.2.7 release notes for details.

## What's changed in Wireguard Client Add-on v0.2.7

### 🚀 Enhancements

- **Replaced netcat with socat**: Improved HTTP server with persistent connections and better performance
- **Unified API**: Combined status and services into single endpoint on port 51821

### ⚠️ Important Note

- **Port configuration migration**: After updating to v0.2.7, if you experience issues with the API (e.g., "WireGuard Unified API disabled (no port exposed)"), you may need to restore default network settings. Go to the add-on configuration → Network section → Click "Restore defaults" to update the port from the old configuration (e.g., port 80) to the new unified API port (51821). This is a known migration issue when upgrading from previous versions.

## What's changed in Wireguard Client Add-on v0.2.6

### 🛠 Fixes

- **Fixed port conflicts**: Separated status API (port 51821) and services API (port 51822) to prevent conflicts
- **Fixed API documentation**: Updated documentation with correct hostname and port configurations

### 🚀 Enhancements

- **Enhanced API**: Extended status API with comprehensive sensor data including traffic statistics, uptime, and peer information
- **Service endpoints**: Added RESTful endpoints for VPN actions (reconnect, restart, test)
- **Smart testing**: Comprehensive connection test that checks interface status, handshake validity, and server connectivity
- **Home Assistant integration**: Full compatibility with RESTful sensor platform for seamless automation
- **Code optimization**: Cleaned up redundant endpoints and unused variables for better performance
- **Non-standard ports**: Uses ports 51821 and 51822 to avoid conflicts with common services
- **Comprehensive documentation**: Added detailed API documentation with examples for sensors and services

## What's changed in Wireguard Client Add-on v0.2.5

### 🛠 Fixes

- **Fixed "wg0 already exists" error**: Improved startup and shutdown scripts to handle existing WireGuard interfaces gracefully
- **Enhanced error handling**: Added automatic cleanup of existing interfaces before starting new connections
- **Fixed interface cleanup**: Better handling of stale WireGuard interfaces during addon restarts

### 🚀 Enhancements

- **Improved startup script**: Now detects and cleans up existing WireGuard interfaces automatically
- **Enhanced shutdown script**: Better cleanup process with fallback manual interface removal
- **Better logging**: More detailed logging for troubleshooting interface conflicts
- **Robust interface management**: Automatic detection and cleanup of stale WireGuard interfaces

## What's changed in Wireguard Client Add-on v0.2.4

### 🛠 Fixes

- **Fixed wireguard-tools version conflict**: Updated from 1.0.20210914-r4 to 1.0.20250521-r0 to resolve package conflicts
- **Fixed base image compatibility**: Updated from 16.3.4 to 18.1.4 for better Alpine Linux compatibility

### 💣 BREAKING CHANGES

- **Removed support for deprecated architectures**: Following Home Assistant's deprecation notice, removed support for i386, armhf, and armv7 architectures. Only aarch64 and amd64 are now supported.
- Aligned with Home Assistant's official architecture support policy
- Simplified build process by removing legacy architecture support

## What's changed in Wireguard Client Add-on v0.2.3

### 🛠 Fixs

- Bump wireguard-tools to 1.0.20210914-r4

## What’s changed in Wireguard Client Add-on v0.2.2

### 🛠 Fixs

- Fixed json formatting for api (thanks to @olpal )

## What’s changed in Wireguard Client Add-on v0.2.1

## 🚀 Enhancements

- Add MTU configuration param
- Readme fix

## What’s changed in Wireguard Client Add-on v0.2.0

## 🚀 Enhancements

- Migrate JSON config to YAML
- Upgrade add-on base image to 11.0.0

### ⬆️ Dependency updates

- Upgrade wireguard-tools to 1.0.20210914-r0

## What’s changed in Wireguard Client Add-on v0.1.9

### 💣 BREAKING CHANGES

- new peers section in order to configure several peer connection (thanks to Stefan Berggren aka "nsg" https://github.com/nsg for suggest me this feature and give me some hints with his PR)

```yaml
interface:
  private_key: test_key
  address: 10.6.0.2
  dns:
    - 8.8.8.8
    - 8.8.4.4
  post_up: iptables -t nat -A POSTROUTING -o wg0 -j MASQUERADE
  post_down: iptables -t nat -D POSTROUTING -o wg0 -j MASQUERADE
peer:
  public_key: test_key
  pre_shared_key: test_key
  endpoint: xxxxxxxxxxxxxxx.duckdns.org:51820
  allowed_ips:
    - 10.6.0.0/24
  persistent_keep_alive: 25
```

should be re-configured in

```yaml
interface:
  private_key: test_key
  address: 10.6.0.2
  dns:
    - 8.8.8.8
    - 8.8.4.4
  post_up: iptables -t nat -A POSTROUTING -o wg0 -j MASQUERADE
  post_down: iptables -t nat -D POSTROUTING -o wg0 -j MASQUERADE
peers:
  - public_key: test_key
    pre_shared_key: test_key
    endpoint: xxxxxxxxxxxxxxx.duckdns.org:51820
    allowed_ips:
      - 10.6.0.0/24
    persistent_keep_alive: "25"
  - public_key: test_key
    pre_shared_key: test_key
    endpoint: yyyyyyyyyyyyyyy.duckdns.org:51820
    allowed_ips:
      - 10.6.0.1/24
    persistent_keep_alive: "26"
```

- `dns`,`post_up`,`post_down` have become optional params

## What’s changed in Wireguard Client Add-on v0.1.8

### 🛠 Fixs

- hotfix to REST API service port (thanks to Klaus-Uwe Mitterer aka "Kumi" https://github.com/kumitterer)

### 🚀 Improvements

- Removing unuseful default Wireguard port specification field
- Upgrade add-on base image to 10.0.1
- Upgrade wireguard-tools version to 1.0.20210424-r0

## What’s changed in Wireguard Client Add-on v0.1.7

### 🛠 Fixs

- hotfix to REST API service

## What’s changed in Wireguard Client Add-on v0.1.6

### 🚀 Improvements

- Optional `pre_shared_key` parameter
- Simple Rest API in order to expose Wireguard status in `sensor` configuration

### 🛠 Fixs

- `interface.address` is not hardcoded to its `/24` mask ~> if mask not specified then `/24`will be applied otherwise it is possible to assign `10.6.0.0/32`

### ⬆️ Dependency updates

- Upgrade add-on base image to 9.2.0
