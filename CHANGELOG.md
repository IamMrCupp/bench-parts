# Changelog

## [0.7.3](https://github.com/IamMrCupp/bench-parts/compare/v0.7.2...v0.7.3) (2026-12-29)


### Documentation

* add drawer labels, and the image is public ([74b0dcd](https://github.com/IamMrCupp/bench-parts/commit/74b0dcdb6182ad03bac2850eaa540bc1879e74b5))
* add drawer labels, and the image is public ([2c40508](https://github.com/IamMrCupp/bench-parts/commit/2c405089b202ca6b8a9677632c41b5603d55e05d))

## [0.7.2](https://github.com/IamMrCupp/bench-parts/compare/v0.7.1...v0.7.2) (2026-12-03)


### Bug Fixes

* **macos:** staple the notarization ticket to the app inside the .dmg ([114d44d](https://github.com/IamMrCupp/bench-parts/commit/114d44d412ee2ce956835a2348e40fbc37e17435))
* **macos:** staple the notarization ticket to the app inside the .dmg ([21ec2a8](https://github.com/IamMrCupp/bench-parts/commit/21ec2a8881f7962e8c6185b9ecc3d8fb73128974))

## [0.7.1](https://github.com/IamMrCupp/bench-parts/compare/v0.7.0...v0.7.1) (2026-11-24)


### Bug Fixes

* **serve:** believe forwarded headers only from trusted proxies ([#151](https://github.com/IamMrCupp/bench-parts/issues/151)) ([96b86b6](https://github.com/IamMrCupp/bench-parts/commit/96b86b68e9e243eab1f93d50d08e7d5fb39057e7))
* **serve:** believe forwarded headers only from trusted proxies ([#151](https://github.com/IamMrCupp/bench-parts/issues/151)) ([102d77c](https://github.com/IamMrCupp/bench-parts/commit/102d77ca6ce7e14e2023ba042b3f9254a5fdef87))
* **serve:** believe no forwarded headers unless a proxy is listed ([#151](https://github.com/IamMrCupp/bench-parts/issues/151)) ([791f70f](https://github.com/IamMrCupp/bench-parts/commit/791f70f2c2749b3acc7d9c47b3958862f0c86b1d))

## [0.7.0](https://github.com/IamMrCupp/bench-parts/compare/v0.6.0...v0.7.0) (2026-11-22)


### Features

* **web:** burnwright look with light, dark and custom themes ([3ead52b](https://github.com/IamMrCupp/bench-parts/commit/3ead52b21abaccb822ccf878271ec43963c1b8d9))
* **web:** burnwright look with light, dark and custom themes ([c355d8b](https://github.com/IamMrCupp/bench-parts/commit/c355d8ba320d28981d5072e9a9b8b1f749b7e585))

## [0.6.0](https://github.com/IamMrCupp/bench-parts/compare/v0.5.1...v0.6.0) (2026-11-17)


### Features

* **app:** show a Source link in the footer of every page ([e38e037](https://github.com/IamMrCupp/bench-parts/commit/e38e0377f00324cc585cc7371003a0392caf673f))


### Documentation

* **readme:** say the source link wants an http(s) address ([e38e037](https://github.com/IamMrCupp/bench-parts/commit/e38e0377f00324cc585cc7371003a0392caf673f))

## [0.5.1](https://github.com/IamMrCupp/bench-parts/compare/v0.5.0...v0.5.1) (2026-11-17)


### Bug Fixes

* **license:** relicense to AGPL-3.0-or-later ([236f8c7](https://github.com/IamMrCupp/bench-parts/commit/236f8c703ccbba2da798c29f77f54bcae933258e))

## [0.5.0](https://github.com/IamMrCupp/bench-parts/compare/v0.4.0...v0.5.0) (2026-11-17)


### Features

* **app:** the packaged app's binary takes the command line's commands ([8a6442a](https://github.com/IamMrCupp/bench-parts/commit/8a6442ab57fe35f3ce9fcfdd12490666d3146a08))


### Bug Fixes

* **app:** a command's output goes to stdout, not the system log ([7486ab7](https://github.com/IamMrCupp/bench-parts/commit/7486ab711a188025bc2f46a7e0596b2f1e434ceb))


### Documentation

* **readme:** the bench apt repo and bench-suite as a way to install ([edf8002](https://github.com/IamMrCupp/bench-parts/commit/edf800261bdfaa16f5009713869dc38c8cb9ba1e))

## [0.4.0](https://github.com/IamMrCupp/bench-parts/compare/v0.3.0...v0.4.0) (2026-11-08)


### Features

* **app:** name the app and version on /healthz ([3916009](https://github.com/IamMrCupp/bench-parts/commit/3916009bda4286dd398d9760f80f11c6db948a1d))
* **app:** name the app and version on /healthz ([5607ab2](https://github.com/IamMrCupp/bench-parts/commit/5607ab2effc09eab521eff0c62d48ce387e35740))
* **cli:** add set-password --stdin/--generate and new-token --print ([ba96d77](https://github.com/IamMrCupp/bench-parts/commit/ba96d77716364e0d1fb9b779b6e2b8ecc916dc38))
* **cli:** add set-password --stdin/--generate and new-token --print ([4e345e2](https://github.com/IamMrCupp/bench-parts/commit/4e345e2646c47def77c029f4b3dd34519d68df2f))
* **cli:** serve defaults to port 8402 ([5683957](https://github.com/IamMrCupp/bench-parts/commit/56839573fd5becb339c14a74218dcddf7d86970c))
* **packaging:** default host port 8402, keeping 8000 on upgraded installs ([c26cc0c](https://github.com/IamMrCupp/bench-parts/commit/c26cc0cee7e4133a4de7eb3ee629c1c99901ec9a))
* **packaging:** default host port 8402, keeping 8000 on upgraded installs ([dd81527](https://github.com/IamMrCupp/bench-parts/commit/dd81527bb209b1b1d8caee2d9cca8d27d96ef862))


### Bug Fixes

* **deb:** record the port on install so upgrades don't pin new installs to 8000 ([130b6ea](https://github.com/IamMrCupp/bench-parts/commit/130b6ea27d4714662c28ac7f4547618f6b6e3bb0))

## [0.3.0](https://github.com/IamMrCupp/bench-parts/compare/v0.2.2...v0.3.0) (2026-11-06)


### Features

* **assets:** add asset JSON API (list, assign, return) ([76fef26](https://github.com/IamMrCupp/bench-parts/commit/76fef26794c0bbede8f61d37e0166773077f1e62))
* **assets:** add asset model and assign/return store (schema v6) ([ee20cbb](https://github.com/IamMrCupp/bench-parts/commit/ee20cbb86141e0723b461d743fbceedbd5d9b178))
* **assets:** add asset web UI (catalogue, add/edit, assign/return) ([0eaede8](https://github.com/IamMrCupp/bench-parts/commit/0eaede89814f3851d81202f1f91d6e4746987ce0))
* **assets:** asset JSON API (list, assign, return) ([84cdc56](https://github.com/IamMrCupp/bench-parts/commit/84cdc56dbc9db3fed86e7470489456e6eb45ac30))
* **assets:** asset model and assign/return store (schema v6) ([aea574f](https://github.com/IamMrCupp/bench-parts/commit/aea574f966b5508da2b437877d5747892b2a74a9))
* **assets:** asset web UI (catalogue, add/edit, assign/return) ([837a1a9](https://github.com/IamMrCupp/bench-parts/commit/837a1a977590215e2f6007a2ddc66db90b854dab))
* **assets:** seed real bench test gear (idempotent loader) ([f39b2cf](https://github.com/IamMrCupp/bench-parts/commit/f39b2cfe772854a304529447b43d65fcce0d9c5b))
* **assets:** seed real bench test gear (idempotent loader) ([3f02133](https://github.com/IamMrCupp/bench-parts/commit/3f02133e2280a2e9ab516abaecc761f8da115371))

## [0.2.2](https://github.com/IamMrCupp/bench-parts/compare/v0.2.1...v0.2.2) (2026-10-12)


### Bug Fixes

* **release:** download only the installer artifacts, not the image build record ([46a367c](https://github.com/IamMrCupp/bench-parts/commit/46a367c6278c289f583e25042b8fd715beffa8ff))


### Documentation

* **readme:** the tray apps come from releases, not every PR ([a479984](https://github.com/IamMrCupp/bench-parts/commit/a47998444d8b717f364b0c8f903cabb307a9c039))

## [0.2.1](https://github.com/IamMrCupp/bench-parts/compare/v0.2.0...v0.2.1) (2026-09-29)


### Documentation

* **readme:** describe the service's systemd sandbox ([ef85ce5](https://github.com/IamMrCupp/bench-parts/commit/ef85ce5fce700db9b082150112e29353a4891632))

## [0.2.0](https://github.com/IamMrCupp/bench-parts/compare/v0.1.0...v0.2.0) (2026-09-26)


### Features

* **cli:** run without a cluster via a serve command, a data folder and a settings file ([031cafb](https://github.com/IamMrCupp/bench-parts/commit/031cafb6f189e45d39b8581a352c04636cd00fdf))
* **deb:** a .deb that runs bench-parts as a systemd service ([757396b](https://github.com/IamMrCupp/bench-parts/commit/757396bad87d619b9542472115a9a75ec5561706))
* **deploy:** a reusable kustomize base for Kubernetes ([8ef25cd](https://github.com/IamMrCupp/bench-parts/commit/8ef25cdebb89a3d8c43aa76cfd1cc413660f35ef))
* **image:** versioned release images, a compose file, and serve as the container entrypoint ([5b4fdd5](https://github.com/IamMrCupp/bench-parts/commit/5b4fdd5c3a9a7fb789b555d062ae7fd773c1cc25))
* **tray:** a menu-bar / tray app for macOS and Windows ([10882e1](https://github.com/IamMrCupp/bench-parts/commit/10882e181bd380ded2581cbf2aaa2436ad6686ca))

## 0.1.0 (2026-09-23)

Baseline: everything on `main` before release automation. Releases after this
one are cut by release-please from conventional commits.
