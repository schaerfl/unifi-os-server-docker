# UniFi OS Server container architecture

<!-- graph: unifi-os-server-docker -->

Ubiquiti distributes the runtime as an embedded OCI image inside its installer.
This repo extracts that Debian-based runtime, adds Docker-specific startup
configuration, and provides a Compose deployment example.

## Components

| ID | Component | Source |
| --- | --- | --- |
| build | Local build targets for amd64 and arm64 | [Makefile](Makefile) |
| firmware | Resolve Ubiquiti installer URL and metadata by version and architecture | [Firmware lookup](scripts/uos-fw.sh) |
| extract | Download and verify the installer, then load its embedded OCI image into Docker | [Extraction script](scripts/extract-base.sh) |
| base | Extracted Ubiquiti root filesystem and systemd services | [Base image contract](Dockerfile) |
| image | Final runtime image with entrypoint and journald configuration | [Dockerfile](Dockerfile) |
| entrypoint | Prepare persistent state and runtime configuration, then exec systemd | [Entrypoint script](scripts/entrypoint.sh) |
| journal | Container journal isolation settings | [Journald config](config/journald-container.conf) |
| compose | Docker runtime settings including mounts, environment and ports | [Compose](docker-compose.yml), [environment example](.env.example) |
| volume | Single persistent /unifi volume for UniFi state | [Entrypoint script](scripts/entrypoint.sh), [volumes reference](README.md#volumes--mounts) |

## Dependencies

| From | Relationship | To | Evidence |
| --- | --- | --- | --- |
| build | invokes | extract | [Build targets](Makefile) |
| build | builds | image | [Build targets](Makefile) |
| extract | resolves release metadata via | firmware | [Extraction script](scripts/extract-base.sh) |
| extract | loads | base | [Extraction script](scripts/extract-base.sh) |
| image | inherits runtime from | base | [Dockerfile](Dockerfile) |
| image | installs and invokes | entrypoint | [Dockerfile](Dockerfile) |
| image | installs | journal | [Dockerfile](Dockerfile) |
| entrypoint | boots systemd from | base | [Entrypoint script](scripts/entrypoint.sh) |
| entrypoint | redirects state into | volume | [Entrypoint script](scripts/entrypoint.sh) |
| compose | pulls | image | [Compose](docker-compose.yml) |
| compose | mounts | volume | [Compose](docker-compose.yml) |

## Where to start

- For an installer release bump, compare the [local build defaults](Makefile)
  and [Dockerfile](Dockerfile) with the release resolved by the [firmware lookup](scripts/uos-fw.sh).
- For startup changes, trace the Compose settings through the entrypoint and
  check the [environment and port reference](README.md#environment-variables).
