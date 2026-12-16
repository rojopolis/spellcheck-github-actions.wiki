# Hello

Welcome to the spellcheck-github-actions wiki!

## Support for older versions

The Docker image is served from DockerHub. As new images are released and uploaded, older images are showing a decline in use, indicated by lack of downloads/pulls.

Images are currently deleted manually. If you are using an older version, this might cause you issues that require an update to your action configuration, [Dependabot](https://github.com/dependabot) or [Renovate](https://github.com/marketplace/renovate) can assist in maintenance and even automating this.

As noted the `latest` image is not regarded as _stable_, so relying on this image might cause other issues.

Currently a sunset policy and schedule has not been put in place and deletion of older versions/images has not been scheduled as such. If this causes any issues please open an issue with the issue tracker.

### Sunset Policy

- Exact versions (`X.X.X`) are available for 365 days
- Canonical versions (`vX`) will be available _forever_

Exact versions during the beta (`0.X.X`) are expected to be available for 365 days. With the first stable version (`1.0.0`), a formal support duration policy is yet to be clarified — currently using 365 days (1 year) as interim, pending review and formalization of the release cycles.

- The canonical version `v0`, will always point to the latest beta release (`0.X.X`)
- The canonical version `v1`, will always point to the latest release in the `1.X.X` series
- `v2` to the latest stable release in the `2.X.X` series and so forth

Canonical versions (`vX`) are expected to be available forever or as long as a release is deemed useful and cohesive. If and when several major versions become available (`X.0.0`), older releases will be announced to be EOL.

- Exact versions are made available via the GitHub marketplace and updates can be handled directly and automatically via [Dependabot](https://github.com/features/security), [Renovate](https://github.com/marketplace/renovate) or manually
- Canonical versions are not explicitly made to the GitHub Marketplace and maintenance will be handled indirectly and automatically. By automatically, the updates are made due to the fact that the canonical versions are just tags and they always point to the latest release in their respective series

Announcements will primarily be made in the [Discussion section](https://github.com/rojopolis/spellcheck-github-actions/discussions) of the repository.

```mermaid
gantt
    title Sunset Schedule for Spellcheck GitHub Action
    dateFormat  YYYY-MM-DD
    section Pre Docker Repository Use
    Release 0.1.0   :0.1.0, 2019-05-23, 1d
    Release 0.2.0   :0.1.0, 2019-05-24, 1d
    Release 0.3.0   :0.4.0, 2020-02-14, 1d
    Release 0.4.0   :0.5.0, 2020-05-28, 1d
    section Prebuilt Docker Sunsetted
    Release 0.5.0   :0.5.0, 2020-06-05, 365d
    Release 0.6.0   :0.6.0, 2020-10-18, 365d
    Release 0.7.0   :0.7.0, 2020-12-14, 365d
    Release 0.8.0   :0.8.0, 2021-01-08, 365d
    Release 0.9.0   :0.9.0, 2021-01-11, 365d
    Release 0.9.1   :0.9.0, 2021-01-12, 365d
    Release 0.10.0  :0.10.0, 2021-02-06, 365d
    Release 0.11.0  :0.11.0, 2021-02-19, 365d
    Release 0.12.0  :0.12.0, 2021-02-22, 365d
    Release 0.13.0  :0.13.0, 2021-04-14, 365d
    Release 0.14.0  :0.14.0, 2021-05-13, 365d
    Release 0.15.0  :0.15.0, 2021-08-13, 365d
    Release 0.16.0  :0.16.0, 2021-08-15, 365d
    Release 0.17.0  :0.17.0, 2021-10-14, 365d
    Release 0.18.0  :0.18.0, 2021-10-31, 365d
    Release 0.19.0  :0.19.0, 2021-12-18, 365d
    Release 0.20.0  :0.20.0, 2021-12-21, 365d
    Release 0.21.0  :0.21.0, 2022-01-24, 365d
    Release 0.21.1  :0.21.1, 2022-01-25, 365d
    Release 0.22.0  :0.22.0, 2022-02-21, 365d
    Release 0.22.1  :0.22.1, 2022-02-23, 365d
    Release 0.23.0  :0.23.0, 2022-04-09, 365d
    Release 0.23.1  :0.23.1, 2022-05-05, 365d
    Release 0.23.2  :0.23.2, 2022-05-05, 365d
    Release 0.24.0  :0.24.0, 2022-05-17, 365d
    Release 0.25.0  :0.25.0, 2022-07-08, 365d
    Release 0.26.0  :0.26.0, 2022-08-04, 365d
    section Prebuilt Docker In process of being sunsetted
    Release 0.27.0  :0.27.0, 2022-09-09, 365d
    section Prebuilt Docker Available
    Release 0.28.0  :0.28.0, 2022-11-16, 365d
    Release 0.29.0  :0.29.0, 2022-12-29, 365d
    Release 0.30.0  :0.30.0, 2023-02-20, 365d
    Release 0.31.0  :0.31.0, 2023-05-16, 365d
    Release 0.32.0  :0.32.0, 2023-05-18, 365d
    Release 0.33.0  :0.33.0, 2023-06-16, 365d
    Release 0.33.1  :0.33.1, 2023-07-13, 365d
    Release 0.34.0  :0.34.0, 2023-09-29, 365d
    Release 0.35.0  :0.35.0, 2023-11-16, 365d
    Release 0.36.0  :0.36.0, 2024-02-06, 365d
    Release 0.37.0  :0.37.0, 2024-06-01, 365d
    Release 0.38.0  :0.38.0, 2024-06-13, 365d
    Release 0.39.0  :0.39.0, 2024-07-17, 365d
    Release 0.40.0  :0.40.0, 2024-07-18, 365d
    Release 0.41.0  :0.41.0, 2024-08-12, 365d
    Release 0.42.0  :0.42.0, 2024-09-22, 365d
    Release 0.43.0  :0.43.0, 2024-10-08, 365d
    Release 0.43.1  :0.43.1, 2024-10-17, 365d
    Release 0.44.0  :0.44.0, 2024-10-25, 365d
    Release 0.45.0  :0.45.0, 2024-11-05, 365d
    Release 0.46.0  :0.46.0, 2025-01-07, 365d
    Release 0.47.0  :0.47.0, 2025-02-11, 365d
    Release 0.48.0  :0.48.0, 2025-04-02, 365d
    Release 0.49.0  :0.49.0, 2025-05-22, 365d
    Release 0.50.0  :0.50.0, 2025-06-16, 365d
    Release 0.51.0  :0.51.0, 2025-06-20, 365d
    Release 0.52.0  :0.52.0, 2025-09-10, 365d
    Release 0.53.0  :0.53.0, 2025-10-25, 365d
    Release 0.54.0  :0.54.0, 2025-11-05, 365d
    Release 0.55.0  :0.55.0, 2025-11-27, 365d
    Release 0.56.0  :0.56.0, 2025-12-27, 365d
    Release 0.57.0  :0.57.0, 2026-01-14, 365d
    Release 0.58.0  :0.58.0, 2026-01-20, 365d
    Release 0.59.0  :0.59.0, 2026-03-02, 365d
    Release 0.60.0  :0.60.0, 2026-03-16, 365d
    Release 0.61.0  :0.61.0, 2026-06-14, 365d
    Release 0.62.0  :0.62.0, 2026-06-19, 365d
    Release 0.63.0  :0.63.0, 2026-07-01, 365d
    Release 0.63.1  :0.63.1, 2026-07-30, 365d
    Release 0.64.0  :0.64.0, 2026-07-31, 365d
    Release 0.65.0  :0.65.0, 2026-08-08, 365d
    Release 0.66.0  :0.66.0, 2026-08-11, 365d
    Release 0.67.0  :0.67.0, 2026-10-24, 365d
    Release 0.68.0  :0.68.0, 2026-10-24, 365d
    Release 0.69.0  :0.69.0, 2026-11-03, 365d
    Release 0.70.0  :0.70.0, 2026-11-22, 365d
    Release 0.71.0  :0.71.0, 2026-11-25, 365d
    Release 1.0.0   :1.0.0, 2026-11-25, 365d
    Release 1.0.1   :1.0.1, 2026-12-01, 365d
    Release 1.0.2   :1.0.2, 2026-12-16, 365d
    latest (master) :latest, 2026-12-16, 2026-12-16
    section Canonical Versions
    Release v0      :v0, 2020-06-05, 2027-11-25
    Release v1      :v1, 2026-11-25, 2030-11-25
```
