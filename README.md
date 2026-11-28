# satisfactory

![Version: 0.1.0](https://img.shields.io/badge/Version-0.1.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: v1.10.0](https://img.shields.io/badge/AppVersion-v1.10.0-informational?style=flat-square)

Satisfactory dedicated server (wolveix/satisfactory-server image)

**Homepage:** <https://github.com/Gilk260/helm-satisfactory>

Image and game docs: https://github.com/robtme/satisfactory-server (published as `wolveix/satisfactory-server`).

## Usage

Consumed from git by tag (no Helm repository). Argo CD source:

```yaml
repoURL: https://github.com/Gilk260/helm-satisfactory
path: .
targetRevision: v0.1.0
```

## Notes

- Runs as the image's `steam` user (1000:1000), all capabilities dropped. The image refuses any other
  non-root UID without a rebuild.
- Two volumes: `/config` (saves, blueprints, settings: back it up) and `/config/gamefiles` (the game
  install, re-downloaded by steamcmd when lost).
- The first start downloads the game: the startup probe allows an hour.
- Claim the server in-game right after the first start: an unclaimed server goes to whoever claims it
  first. `SERVERADMINPASSWORD` can claim it automatically, but load it with `envFrom` from a Secret.
- Clients connect on 7777 (TCP API and UDP game) and 8888 (TCP messaging).

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| Gilk | <Gilk260@gmail.com> |  |

## Source Code

* <https://github.com/robtme/satisfactory-server>

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| env | object | `{"MAXPLAYERS":"4","SKIPUPDATE":"false","STEAMBETA":"false"}` | Environment variables of the image (MAXPLAYERS, SKIPUPDATE, STEAMBETA...), see the image README. Do not put SERVERADMINPASSWORD here: claim the server in-game, or load it from a Secret with `envFrom`. |
| envFrom | list | `[]` | Extra `envFrom` sources, e.g. a Secret holding SERVERADMINPASSWORD and SERVERPASSWORD. |
| image.repository | string | `"wolveix/satisfactory-server"` | Image repository. Docs: https://github.com/robtme/satisfactory-server |
| image.tag | string | `""` | Image tag (defaults to the chart appVersion). It versions the wrapper scripts only: the game is updated by steamcmd on every start unless `SKIPUPDATE=true`. |
| nodeSelector | object | `{}` | Node selector, e.g. to keep the pod next to its volumes. |
| persistence.config.annotations | object | `{}` | PVC annotations, e.g. `argocd.argoproj.io/sync-options: Delete=false` to keep the saves when the app is removed. |
| persistence.config.size | string | `"2Gi"` | Size of the `/config` volume. |
| persistence.config.storageClass | string | `""` | Storage class of the saves, blueprints and server settings volume (`/config`). Empty: cluster default. |
| persistence.gamefiles.annotations | object | `{}` | PVC annotations. |
| persistence.gamefiles.size | string | `"25Gi"` | Size of the game install volume. |
| persistence.gamefiles.storageClass | string | `""` | Storage class of the game install volume (`/config/gamefiles`), re-downloadable. Empty: cluster default. |
| resources | object | `{"limits":{"cpu":"4000m","memory":"10Gi"},"requests":{"cpu":"1000m","memory":"6Gi"}}` | Upstream recommends 8-16 GB of RAM, more late game or past 4 players. |
| service.annotations | object | `{}` | Extra Service annotations. |
| service.externalTrafficPolicy | string | `"Local"` | `Local` keeps the client source IP. |
| service.loadBalancerIP | string | `""` | Fixed address, set as the `metallb.io/loadBalancerIPs` annotation. Empty: any address. |
| service.type | string | `"LoadBalancer"` | Service type. Players connect to port 7777 (TCP and UDP) and 8888 (TCP). |
| startupFailureThreshold | int | `120` | Startup probe failure threshold, at 30 s per probe. The first start downloads the game. |
| terminationGracePeriodSeconds | int | `60` | Grace period: lets the server finish an in-flight autosave. |

## License

Apache License 2.0. See [LICENSE](LICENSE).
