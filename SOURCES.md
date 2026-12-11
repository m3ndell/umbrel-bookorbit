# Sources and research

Research conducted on November 4, 2026.

## Big Bear

- The original repository `bigbeartechworld/big-bear-umbrel` returned HTTP 404 during the research.
- Surviving forks, including [lndr0x/big-bear-umbrel](https://github.com/lndr0x/big-bear-umbrel), [sigmadev21/big-bear-umbrel-Sigma](https://github.com/sigmadev21/big-bear-umbrel-Sigma), [ianooneUknow/big-bear-umbrel](https://github.com/ianooneUknow/big-bear-umbrel), and [sodove/big-bear-umbrel](https://github.com/sodove/big-bear-umbrel), provided the store structure but no BookOrbit or BookLore entry in the default branches examined.
- Even when queried for early November, the Web Archive reported [March 3, 2026, 11:30:31 UTC](https://web.archive.org/web/20260303113031/https://github.com/bigbeartechworld/big-bear-umbrel) as the closest available snapshot. The retrieved repository page contains BookStack but no BookOrbit entry.
- No snapshot was found for the presumed raw path `master/big-bear-umbrel-bookorbit/docker-compose.yml`. This does not prove that such an app or a differently named path never existed. No claim is made that the old BookOrbit configuration has been reconstructed exactly.

## Package foundations

- [Official Umbrel Community App Store template](https://github.com/getumbrel/umbrel-community-app-store): store ID, app prefix, and file structure.
- [BookOrbit 3.6.0](https://github.com/bookorbit/bookorbit/releases/tag/v3.6.0): verified current release at the time of research.
- [Upstream Compose](https://github.com/bookorbit/bookorbit/blob/v3.6.0/docker-compose.yml), [environment variables](https://github.com/bookorbit/bookorbit/blob/v3.6.0/.env.example), [entrypoint](https://github.com/bookorbit/bookorbit/blob/v3.6.0/server/entrypoint.sh): PostgreSQL, persistence, file permissions, and security options.
- [Existing BookOrbit package in the NYTT store](https://github.com/8johnr8/not-your-typical-tech-umbrel/tree/main/nytt-bookorbit): cross-check of Umbrel-specific integration, setup token via `APP_PASSWORD`, key derivation, folder and environment settings. This package is not a Big Bear fork.
- [Official Nextcloud package](https://github.com/getumbrel/umbrel-apps/tree/master/nextcloud): cross-check of `deterministicPassword` and `APP_PASSWORD`.

The application and database digests and their AMD64/ARM64 manifests were verified directly against the container registries. Images in the app listing are referenced from the BookOrbit release tag. BookOrbit itself and its graphics are subject to the respective [upstream license terms](https://github.com/bookorbit/bookorbit/blob/v3.6.0/LICENSE), including the additional notices therein; they are not relicensed under this store's license.
