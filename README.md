# Home Assistant Bigmoby App: WireGuard Client

[![GitHub Release][releases-shield]][releases]
![Project Stage][project-stage-shield]
[![License][license-shield]](LICENSE.md)

![Maintenance][maintenance-shield]
[![GitHub Activity][commits-shield]][commits]

WireGuard: fast, modern, secure VPN tunnel.

## About

[WireGuard®][wireguard] is an extremely simple yet fast and modern VPN that
utilizes state-of-the-art cryptography. It aims to be faster, simpler, leaner,
and more useful than IPsec, while avoiding the massive headache.

It intends to be considerably more performant than OpenVPN. WireGuard is
designed as a general-purpose VPN for running on embedded interfaces and
supercomputers alike, fit for many different circumstances.

Initially released for the Linux kernel, it is now cross-platform (Windows,
macOS, BSD, iOS, Android) and widely deployable,
including via a Hass.io app!

WireGuard is currently under heavy development, but already it might be
regarded as the most secure, easiest to use, and the simplest VPN solution
in the industry.

## Breaking Changes

- **`GET /test` returns `error` when the ping target is unreachable (v0.4.0)**

From version **_0.4.0_**, the `/test` endpoint of the Unified API returns `"result": "error"` (with `"ping": "failed"`) when a ping target is available but does not answer, even if the handshake is recent. Every call runs a fresh check, so it goes back to `success` as soon as the target is reachable again. See [API.md](wireguard_client/API.md#get-test).

- **New repository url**

From version **_0.1.0_** will be dismissed the current repository and this will be the new repository url:

```text
https://github.com/bigmoby/hassio-repository-addon
```

- **Docker Hub pre-build app**

Update migration process from version **_0.0.3-SNAPSHOT_** to version **_0.0.4-SNAPSHOT_** fails because of new Docker Hub pre-build support.
**SO YOU MUST REMOVE AND INSTALL THE NEW APP VERSION** **_MANUALLY._**

## Known issues

- **`can't initialize iptables table 'nat'` after upgrading Home Assistant OS**

```
iptables v1.8.7 (legacy): can't initialize iptables table `nat': Table does not exist (do you need to insmod?)
```

Recent Home Assistant OS kernels no longer provide the legacy iptables modules. `iptables v1.8.7 (legacy)` comes from app version **0.2.2 or older**: update the app. Current versions use the nftables backend and log it at startup (`INFO: iptables: iptables v1.8.13 (nf_tables)`). See [#62](https://github.com/bigmoby/addon-wireguard-client/issues/62).

- **error setting key 'net.ipv4.conf.all.src_valid_mark'**

This app is not compatible with a catch-all value for allowed_ips, like 0.0.0.0/0. If you encounter this error

```
  [#] sysctl -q net.ipv4.conf.all.src_valid_mark=1
  sysctl: error setting key 'net.ipv4.conf.all.src_valid_mark': Read-only file system
```

it's because you are trying to create routes to/from every possible IP through the WireGuard interface. Simply use single ips or ip classes that need to be connected. If you don't own a static ip address you can consider a VPN.

- **Local network services (MQTT, etc.) stop working after starting WireGuard**

If local services like MQTT broker stop communicating with clients in your LAN after starting WireGuard, this is likely a routing issue. WireGuard routes traffic for all IPs listed in `allowed_ips` through the VPN tunnel. To fix this, ensure your `allowed_ips` configuration **only includes remote network IPs** that should go through the VPN, and **excludes your local network ranges** (e.g., `192.168.0.0/16`, `192.168.1.0/24`, `10.0.0.0/8` for local networks). For example, if your local network is `192.168.1.0/24` and you want to access a remote network `10.6.0.0/24` through the VPN, use `allowed_ips: ["10.6.0.0/24"]` and NOT ranges that include your local network.

- **Connection silently fails or no handshake occurs**

Since version v0.2.10 (or later), the `endpoint` configuration for peers is optional to support roaming clients interacting with this app. However, because this app primarily acts as a **Client**, if you are trying to connect to an external VPN server, **you must specify its `endpoint`** (address and port), otherwise your connection will fail to establish silently without emitting any visible configuration errors.

## Automatic Peer Failover

From version **_0.3.0_**, this app supports automatic peer failover. If you have multiple WireGuard servers (for instance, a primary and a backup server in case of power outages), you can configure the client to automatically switch to the alternative peer when connection health degrades.

To enable it, set `failover.enabled: true` in your configuration. The app runs a background watchdog daemon that:
- Monitors connection health based on the latest handshake age (and optionally pinging a VPN internal IP).
- Switches active peers and restarts the tunnel if consecutive failures occur, avoiding routing conflicts (Cryptokey Routing) by only activating the AllowedIPs for the active peer.
- Periodically attempts to revert to the primary peer when running on a backup peer to check if the main server has recovered.

For detailed configuration instructions and examples, see [DOCS.md](wireguard_client/DOCS.md#automatic-peer-failover).

## Contributing

This is an active open-source project. We are always open to people who want to
use the code or contribute to it.

We have set up a separate document containing our
[contribution guidelines](CONTRIBUTING.md).

Using AI tools is welcome, as long as you take full responsibility for your change and leave AI signatures out of commits and pull requests. See [Using AI tools](CONTRIBUTING.md#using-ai-tools).

Thank you for being involved! :heart_eyes:

## Local Development

The repository ships a devcontainer based on `ghcr.io/home-assistant/devcontainer:5-apps` that runs a full Home Assistant (Supervisor beta channel) with this app available as a local app.

1. Open the repository in the devcontainer ("Dev Containers: Reopen in Container").
2. Run the **Start Home Assistant** task (or `supervisor_run` in a terminal).
3. Open Home Assistant at `http://localhost:8124` and complete the onboarding.
4. Go to **Settings > Apps > App Store**: the app is listed under **Local apps**.

To test your local changes, comment out the `image:` line in `wireguard_client/config.yaml` (do not commit it): the Supervisor then builds the app from the local `Dockerfile` instead of pulling the published image. After changing the code, use **Rebuild** on the app page.

The [`wireguard-server/`](wireguard-server/README.md) folder contains two local WireGuard servers to test the client and the failover.

Every pull request runs the CI (add-on linter, hadolint, shellcheck, yamllint and a test build for amd64/aarch64). Images are published to Docker Hub with the manual **Publish** workflow.

## Sponsor

Please, if You want support this kind of projects:

<a href="https://www.buymeacoffee.com/bigmoby" target="_blank"><img src="https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png" alt="Buy Me A Coffee" style="height: 41px !important;width: 174px !important;box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;-webkit-box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;" ></a>

Many Thanks,

Fabio Mauro

## Authors & contributors

Fabio Mauro Bigmoby

Project forked from [Wireguard app][original_project].

For a full list of all authors and contributors,
check [the contributor's page][contributors].

## License

MIT License

Copyright (c) 2020-2026 Fabio Mauro

Copyright (c) 2019-2020 Franck Nijhof

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

[original_project]: https://github.com/hassio-addons/addon-wireguard
[contributors]: https://github.com/bigmoby/addon-wireguard-client/graphs/contributors
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[commits-shield]: https://img.shields.io/github/commit-activity/y/bigmoby/addon-wireguard-client.svg
[commits]: https://github.com/bigmoby/addon-wireguard-client/commits/main
[discord-ha]: https://discord.gg/c5DvZ4e
[discord-shield]: https://img.shields.io/discord/478094546522079232.svg
[discord]: https://discord.me/hassioaddons
[docs]: https://github.com/bigmoby/addon-wireguard-client/blob/main/wireguard_client/DOCS.md
[issue]: https://img.shields.io/github/issues/bigmoby/addon-wireguard-client.svg
[license-shield]: https://img.shields.io/github/license/bigmoby/addon-wireguard-client.svg
[maintenance-shield]: https://img.shields.io/maintenance/yes/2026.svg
[project-stage-shield]: https://img.shields.io/badge/project%20stage-production%20ready-brightgreen.svg
[reddit]: https://reddit.com/r/homeassistant
[releases-shield]: https://img.shields.io/github/release/bigmoby/addon-wireguard-client.svg
[releases]: https://github.com/bigmoby/addon-wireguard-client/releases
[repository]: https://github.com/bigmoby/hassio-repository-addon
[wireguard]: https://www.wireguard.com
