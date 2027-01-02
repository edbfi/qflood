<p align="center">
  <img src="assets/qflood.svg" alt="qflood logo" width="160">
</p>
<h1 align="center">qflood</h1>
<p align="center"><strong>qBittorrent and the Flood web interface in one VPN-ready container.</strong></p>
<p align="center">
  <a href="https://github.com/edbfi/qflood/actions/workflows/call-build.yml?query=branch%3Arelease"><img src="https://img.shields.io/github/actions/workflow/status/edbfi/qflood/call-build.yml?branch=release&amp;event=push&amp;label=CI&amp;style=flat" alt="CI"></a>
  <a href="https://github.com/moby/moby" title="Moby source, the open-source foundation of Docker Engine"><img src="https://img.shields.io/badge/Docker-2496ED?style=flat&amp;logo=docker&amp;logoColor=white" alt="Docker"></a>
  <a href="https://github.com/qbittorrent/qBittorrent" title="qBittorrent source"><img src="https://img.shields.io/badge/qBittorrent-2F67BA?style=flat&amp;logo=qbittorrent&amp;logoColor=white" alt="qBittorrent"></a>
  <a href="https://github.com/jesec/flood" title="Flood source"><img src="https://img.shields.io/badge/Flood-4A90E2?style=flat" alt="Flood"></a>
  <br>
  <a href="https://github.com/edbfi/qflood/blob/release/LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-blue?style=flat" alt="Image license: GPL-3.0"></a>
</p>

[hotio's rflood image](https://github.com/hotio/rflood) with qBittorrent in place of rTorrent, keeping [Flood](https://github.com/jesec/flood) as the web interface. It uses libtorrent 2.0. Set `LIBTORRENT=v1` to use libtorrent 1.2.

<p align="center"><img src="assets/preview.png" alt="Flood listing twelve torrents with their progress, size and tags" width="720"></p>

## Quick start

```bash
mkdir -p config data
docker run -d --name qflood --restart unless-stopped \
  -p 8080:8080 -p 3000:3000 \
  -e PUID="$(id -u)" -e PGID="$(id -g)" -e TZ=Etc/UTC \
  -e FLOOD_AUTH=true \
  -v "$PWD/config:/config" -v "$PWD/data:/data" \
  ghcr.io/edbfi/qflood:release
```

1. Open qBittorrent at <http://localhost:8080> and log in as `admin` with the temporary password from `docker logs qflood`.
2. Under **Tools → Options**, set your own password in **WebUI** and the default save path to `/data` in **Downloads**. Otherwise the password changes at every start and downloads land in `/config`.
3. Open Flood at <http://localhost:3000> and create an account right away, because the first visitor can claim it. Choose **qBittorrent** as the client, with the URL `http://127.0.0.1:8080` and your qBittorrent login.

> [!WARNING]
> Without `FLOOD_AUTH=true`, Flood has no login, and anyone who can reach port 3000 has full control. That mode also needs qBittorrent to skip authentication for localhost.

Compose, WireGuard VPN, all variables and image tags: **[full documentation](https://web.edb.fi/containers/qflood/)**.

## License

[GPL-3.0](LICENSE) for this image. qBittorrent, Flood and the other bundled software keep their own licenses.
