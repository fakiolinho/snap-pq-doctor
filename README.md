# pq-doctor Snap

Snap package for [pq-doctor](https://github.com/fakiolinho/pq-doctor).

## Build and publish

Requires a Snap Store account and `snapcraft`:

```bash
snapcraft login
snapcraft pack
snapcraft upload pq-doctor_0.26.0_amd64.snap --release=stable
snapcraft upload pq-doctor_0.26.0_arm64.snap --release=stable
```

Classic confinement is required because `pq-doctor scan` reads host
configuration and `/proc` for the local audit.
