# Gladys Assistant for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Gladys Assistant](https://gladysassistant.com/) — an open-source,
privacy-first home automation platform: dashboard, scenes and
built-in integrations in the web interface — for TerraMaster NAS
devices running TOS 7.0+.

Single container. Packaged from the official Gladys Docker image
on Docker Hub, `gladysassistant/gladys:v5.3.7` (package version is
5.3.7).

## License

Gladys Assistant is licensed under the **Apache License 2.0** (see
`upstream-LICENSE.txt`). No enterprise/premium carve-out. Gladys
Plus is an optional separate paid service, not included and not
required.

## First run

Gladys has **no default password and no pre-created account**. On
first start, open the web interface and complete the signup wizard
to create the administrator account — do this before anyone else
can reach the port, because until the first account exists, whoever
reaches the port first can create it. All data is stored in the TOS
data folder — back it up with the rest of the NAS data.

Only the web interface port is published (18123 → 80). Without host
networking there is no `gladysassistant.local` name and mDNS/UPnP
discovery may not find devices (enter addresses manually where
supported). Without the Docker socket, Docker-managed integrations
(MQTT broker, Zigbee2MQTT, Node-RED, Z-Wave JS UI, external
integration containers) and in-app self-upgrade are unavailable. No
USB/Bluetooth hardware access and no host reboot/shutdown.

## Package contents

The submitted package (`gladys-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development
Guide, Chapter 9 (Docker Development) and contains exactly four
files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `gladys-fe2131art.lang` | Multilingual listing text (26 languages) |
| `gladys-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`gladysassistant/gladys:v5.3.7`
(multi-architecture: `linux/amd64` + `linux/arm64`), pinned to a
fixed tag. Only the web interface port is published
(18123 → 80). The healthcheck probes the unauthenticated
`GET /api/v1/ping` endpoint.

## Rebuilding

`build_packages.py` rebuilds the submitted package deterministically
from `src/gladys/` — rebuilding the same sources reproduces the
same sha256 for both archives:

```sh
python3 build_packages.py
```

Submitted digests:

- x86_64: `ee1aecd8feda02523ac1d49a6e3fce938db7344e8d66b2e8b28e9d72c3146a63`
- aarch64: `9aac89848d8242c7bf36a83a83774aff7a6ee2babd8d5732c6284294e7e25485`
