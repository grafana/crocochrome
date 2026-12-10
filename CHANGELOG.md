# Changelog

## [0.14.5](https://github.com/grafana/crocochrome/compare/v0.14.4...v0.14.5) (2026-12-10)


### Miscellaneous Chores

* Update actions/setup-go digest to d8cbb80 ([#631](https://github.com/grafana/crocochrome/issues/631)) ([3ab3991](https://github.com/grafana/crocochrome/commit/3ab3991e56b10669d6eb2f96dc09f168ee84b882))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v2.2.0 ([#633](https://github.com/grafana/crocochrome/issues/633)) ([bfeab96](https://github.com/grafana/crocochrome/commit/bfeab96a90aee97c381ebcd58c7bc95bd636643f))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v2.2.1 ([#636](https://github.com/grafana/crocochrome/issues/636)) ([ddc77f7](https://github.com/grafana/crocochrome/commit/ddc77f74f79198023ebc09080bfa52cb91f7f082))

## [0.14.4](https://github.com/grafana/crocochrome/compare/v0.14.3...v0.14.4) (2026-12-01)


### Miscellaneous Chores

* Update actions/setup-go action to v7.1.0 ([#632](https://github.com/grafana/crocochrome/issues/632)) ([f8054a4](https://github.com/grafana/crocochrome/commit/f8054a44f2b790452174eeb4afb90b2cdc4d1f2e))

## [0.14.3](https://github.com/grafana/crocochrome/compare/v0.14.2...v0.14.3) (2026-11-18)


### Miscellaneous Chores

* Update ghcr.io/grafana/grafana-build-tools Docker tag to v2.0.1 ([#626](https://github.com/grafana/crocochrome/issues/626)) ([5744bab](https://github.com/grafana/crocochrome/commit/5744bab9ee6b80d20d28a2f8b17d77323264defb))
* Update grafana/k6-v2 Docker tag to v2.4.0 ([#627](https://github.com/grafana/crocochrome/issues/627)) ([4c1d58f](https://github.com/grafana/crocochrome/commit/4c1d58ffdb772b4d82cffa7760771a312bd6036e))

## [0.14.2](https://github.com/grafana/crocochrome/compare/v0.14.1...v0.14.2) (2026-11-11)


### Miscellaneous Chores

* **deps:** update grafana/shared-workflows/trigger-argo-workflow action to v2.0 ([#609](https://github.com/grafana/crocochrome/issues/609)) ([c5cc4f4](https://github.com/grafana/crocochrome/commit/c5cc4f4d212b890270cd2d715d6defed5c8732fc))
* Update docker/login-action digest to 8aa5831 ([#620](https://github.com/grafana/crocochrome/issues/620)) ([fd470ce](https://github.com/grafana/crocochrome/commit/fd470cebf744ca2bd4c9431550b84ad074eb0c7d))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v156 ([#623](https://github.com/grafana/crocochrome/issues/623)) ([c00523d](https://github.com/grafana/crocochrome/commit/c00523dbdf1f07e95811b855b923e1d9051c03e0))
* Update module github.com/testcontainers/testcontainers-go to v0.45.0 ([#621](https://github.com/grafana/crocochrome/issues/621)) ([7fcf8c4](https://github.com/grafana/crocochrome/commit/7fcf8c44e6efa74a36f6a496a94a2b534ffc77eb))
* Update module golang.org/x/crypto to v0.59.0 [SECURITY] ([#625](https://github.com/grafana/crocochrome/issues/625)) ([eaecd89](https://github.com/grafana/crocochrome/commit/eaecd8903601aff01f95122db54bfd4fd8d3f8d1))
* Update module golang.org/x/sync to v0.25.0 ([#622](https://github.com/grafana/crocochrome/issues/622)) ([fa1171d](https://github.com/grafana/crocochrome/commit/fa1171d0efcbd2b8d6c4043d9c4fe7749cc652aa))

## [0.14.1](https://github.com/grafana/crocochrome/compare/v0.14.0...v0.14.1) (2026-11-04)


### Fixes

* disable AvoidCorsURLLoaderRestartOnRedirect ([#618](https://github.com/grafana/crocochrome/issues/618)) ([4bf3859](https://github.com/grafana/crocochrome/commit/4bf385942d0ec05238d7b00b909c88fe29f8c497))

## [0.14.0](https://github.com/grafana/crocochrome/compare/v0.13.3...v0.14.0) (2026-11-03)


### Features

* Add unprivileged image ([#587](https://github.com/grafana/crocochrome/issues/587)) ([6995a09](https://github.com/grafana/crocochrome/commit/6995a094129f3a416148f4da9ff8151b67c55f9d))
* **ci:** implement triggering CD on main ([#607](https://github.com/grafana/crocochrome/issues/607)) ([36c7d76](https://github.com/grafana/crocochrome/commit/36c7d7614500f8c55810cd3f35ea1c9424c70c4f))


### Fixes

* Cleanup TempDir in supervisor tests ([#615](https://github.com/grafana/crocochrome/issues/615)) ([5ad9de7](https://github.com/grafana/crocochrome/commit/5ad9de7ca3ca6fff3e03a0cc5d3a76e8a36db990))
* **tests:** Guard log buffers against concurrent writes ([#588](https://github.com/grafana/crocochrome/issues/588)) ([bf2fcf4](https://github.com/grafana/crocochrome/commit/bf2fcf41c238b1c7a75b8ca9570eb47cf912b9f5))


### Miscellaneous Chores

* Update ghcr.io/grafana/chromium-swiftshader-alpine:155.0.8059.84-r0-3.24.3 Docker digest to 2c01a3e ([#611](https://github.com/grafana/crocochrome/issues/611)) ([e0245da](https://github.com/grafana/crocochrome/commit/e0245dae9ad5ddd5f42c73b23e745aebdf42bb6c))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v2 ([#616](https://github.com/grafana/crocochrome/issues/616)) ([8753a36](https://github.com/grafana/crocochrome/commit/8753a36c405bbd186a0c6fcfc3b94aafa3c84182))
* Update module github.com/prometheus/common to v0.73.1 ([#612](https://github.com/grafana/crocochrome/issues/612)) ([0a6f61f](https://github.com/grafana/crocochrome/commit/0a6f61fef452129a5d5d4cac60a6ec7e50720eab))
* Update module go.yaml.in/yaml/v3 to v3.0.6 ([#614](https://github.com/grafana/crocochrome/issues/614)) ([07ef9fa](https://github.com/grafana/crocochrome/commit/07ef9fa85a8e41ded317cde759482700ec66d01c))

## [0.13.3](https://github.com/grafana/crocochrome/compare/v0.13.2...v0.13.3) (2026-10-26)


### Miscellaneous Chores

* Update docker/login-action digest to 81c6f93 ([#606](https://github.com/grafana/crocochrome/issues/606)) ([46d4795](https://github.com/grafana/crocochrome/commit/46d4795c4094166f1083305b1fb433ea3d837149))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v155.0.8059.84-r0-3.24.3 ([#592](https://github.com/grafana/crocochrome/issues/592)) ([7ecbab2](https://github.com/grafana/crocochrome/commit/7ecbab2dc6a27cc5560accd315cafd98c5ade5ba))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.49.0 ([#595](https://github.com/grafana/crocochrome/issues/595)) ([620a29d](https://github.com/grafana/crocochrome/commit/620a29dac7e59610307324d50d2d6e6ee4593af7))
* Update github.com/Azure/go-ansiterm digest to 51075c6 ([#602](https://github.com/grafana/crocochrome/issues/602)) ([d56c809](https://github.com/grafana/crocochrome/commit/d56c8096ff152e805a8d447c921841007d484f05))
* Update github.com/lufia/plan9stats digest to 341c2f0 ([#603](https://github.com/grafana/crocochrome/issues/603)) ([cf9561c](https://github.com/grafana/crocochrome/commit/cf9561c30e507046c4b3b845155473936bed6e62))
* Update github.com/power-devops/perfstat digest to 22a1a46 ([#604](https://github.com/grafana/crocochrome/issues/604)) ([849fbb6](https://github.com/grafana/crocochrome/commit/849fbb6d86572c82b0b8cb6b8a022ca73462b12c))
* Update grafana/k6-v1 Docker tag to v1.8.2 ([#585](https://github.com/grafana/crocochrome/issues/585)) ([7e4e44a](https://github.com/grafana/crocochrome/commit/7e4e44a521b577b9bc7a26575ef21388e9ae8e70))
* Update module github.com/containerd/log to v0.2.0 ([#582](https://github.com/grafana/crocochrome/issues/582)) ([c40492c](https://github.com/grafana/crocochrome/commit/c40492c42a9f30e5cd624eb36d2eed1e95b2b730))
* Update module github.com/docker/go-connections to v0.8.2 ([#583](https://github.com/grafana/crocochrome/issues/583)) ([754dfcd](https://github.com/grafana/crocochrome/commit/754dfcdc8a45a78d0dc5fba7d149747e8d5c43ba))
* Update module github.com/ebitengine/purego to v0.11.2 ([#593](https://github.com/grafana/crocochrome/issues/593)) ([d6cf5c7](https://github.com/grafana/crocochrome/commit/d6cf5c79811bd8e6aec0e47577436bb3455157d1))
* Update module github.com/ebitengine/purego to v0.11.2 ([#594](https://github.com/grafana/crocochrome/issues/594)) ([ee101cb](https://github.com/grafana/crocochrome/commit/ee101cbf18d346db8bc5f8e095c3ac3f2f783111))
* Update module github.com/go-logr/logr to v1.4.4 ([#577](https://github.com/grafana/crocochrome/issues/577)) ([faeaa8a](https://github.com/grafana/crocochrome/commit/faeaa8aeb2177147f5941e0631816a9ef65dcd53))
* Update module github.com/klauspost/compress to v1.20.3 ([#586](https://github.com/grafana/crocochrome/issues/586)) ([3c97e6f](https://github.com/grafana/crocochrome/commit/3c97e6f2c722fd985de48b1010b6ff12777a0f3e))
* Update module github.com/magiconair/properties to v1.18.12 ([#596](https://github.com/grafana/crocochrome/issues/596)) ([3020a7e](https://github.com/grafana/crocochrome/commit/3020a7ea0676d08e94e5b4c333bcafc5cb8dbbd4))
* Update module github.com/Microsoft/go-winio to v0.6.4 ([#578](https://github.com/grafana/crocochrome/issues/578)) ([bb670e8](https://github.com/grafana/crocochrome/commit/bb670e8f99b583796f08e29288ebd242675d925e))
* Update module github.com/moby/moby/api to v1.56.1 ([#574](https://github.com/grafana/crocochrome/issues/574)) ([d4997f1](https://github.com/grafana/crocochrome/commit/d4997f1898c3eb23be6d88823b493107a9434f5f))
* Update module github.com/moby/moby/client to v0.6.2 ([#597](https://github.com/grafana/crocochrome/issues/597)) ([aa26850](https://github.com/grafana/crocochrome/commit/aa268509cab61e993c7d2981dea13af71114f5d6))
* Update module github.com/moby/sys/userns to v0.2.1 ([#598](https://github.com/grafana/crocochrome/issues/598)) ([eca8627](https://github.com/grafana/crocochrome/commit/eca8627c65292d75797debd925dc5a34a55b307a))
* Update module github.com/prometheus/procfs to v0.23.0 ([#605](https://github.com/grafana/crocochrome/issues/605)) ([bb4d271](https://github.com/grafana/crocochrome/commit/bb4d2715aa4d9a49fe05f95683bff702dbbb793d))
* Update module golang.org/x/crypto to v0.58.0 ([#599](https://github.com/grafana/crocochrome/issues/599)) ([3e772ea](https://github.com/grafana/crocochrome/commit/3e772ea463c5bac9c7667c75d7ff145c918c8e8c))
* Update module golang.org/x/sync to v0.24.0 ([#575](https://github.com/grafana/crocochrome/issues/575)) ([37e9567](https://github.com/grafana/crocochrome/commit/37e95672fce0a22974fee037362edf30d6c3a2b0))
* Update module google.golang.org/protobuf to v1.36.12 ([#581](https://github.com/grafana/crocochrome/issues/581)) ([3bfba9e](https://github.com/grafana/crocochrome/commit/3bfba9ed2ce80dfabbb3b3050a0fff6f66061001))
* Update otel-go ([#600](https://github.com/grafana/crocochrome/issues/600)) ([a2ceac2](https://github.com/grafana/crocochrome/commit/a2ceac2b914184f968a92db8345a8e6618d2752c))
* Update prometheus-go ([#576](https://github.com/grafana/crocochrome/issues/576)) ([71a4265](https://github.com/grafana/crocochrome/commit/71a4265723467f8518adc3a74c63d844706e4719))

## [0.13.2](https://github.com/grafana/crocochrome/compare/v0.13.1...v0.13.2) (2026-10-22)


### Fixes

* Distrust compromised eMudhra intermediates in Chromium (CVE-2026-111943) ([#590](https://github.com/grafana/crocochrome/issues/590)) ([5d44a45](https://github.com/grafana/crocochrome/commit/5d44a453c90e90498df565f74727fbc4e6299a4a))


### Miscellaneous Chores

* Build with Go 1.26.10 (CVE-2026-111943) ([#589](https://github.com/grafana/crocochrome/issues/589)) ([0693574](https://github.com/grafana/crocochrome/commit/0693574dbf69fdcbbce963dd0f573fe3458a5f2f))
* Update module github.com/moby/go-archive to v0.3.3 ([#579](https://github.com/grafana/crocochrome/issues/579)) ([5d978fb](https://github.com/grafana/crocochrome/commit/5d978fb34db195d4862c027bf0efef36b0b35a54))
* Update module github.com/shirou/gopsutil/v4 to v4.26.9 ([#580](https://github.com/grafana/crocochrome/issues/580)) ([f1b5690](https://github.com/grafana/crocochrome/commit/f1b5690176823c8e004f04bd169e076262d70e9c))

## [0.13.1](https://github.com/grafana/crocochrome/compare/v0.13.0...v0.13.1) (2026-10-01)


### Fixes

* update compute user agent error log ([#570](https://github.com/grafana/crocochrome/issues/570)) ([97b0eb2](https://github.com/grafana/crocochrome/commit/97b0eb20a3fbfde12a6404b42c911e59d8aacc6d))


### Miscellaneous Chores

* Update docker/build-push-action digest to c3c9e26 ([#559](https://github.com/grafana/crocochrome/issues/559)) ([b94399b](https://github.com/grafana/crocochrome/commit/b94399bbb141fa68e09d82a95e7f1aa00879e219))
* Update docker/setup-buildx-action digest to f87e599 ([#561](https://github.com/grafana/crocochrome/issues/561)) ([fdc800c](https://github.com/grafana/crocochrome/commit/fdc800c5c1a82e8bc5a6cdfd704618c65d94d319))
* Update docker/setup-qemu-action digest to 9901266 ([#560](https://github.com/grafana/crocochrome/issues/560)) ([291e6d1](https://github.com/grafana/crocochrome/commit/291e6d11218eeece3e977d8516e98fca705f44d2))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.48.0 ([#573](https://github.com/grafana/crocochrome/issues/573)) ([46ea981](https://github.com/grafana/crocochrome/commit/46ea9817b63072d17fdabcecc5794151455bb842))
* Update grafana/k6-v2 Docker tag to v2.3.0 ([#567](https://github.com/grafana/crocochrome/issues/567)) ([87d8c4e](https://github.com/grafana/crocochrome/commit/87d8c4e72dc3eda2fe63576fccb45206c155ff37))

## [0.13.0](https://github.com/grafana/crocochrome/compare/v0.12.12...v0.13.0) (2026-09-28)


### Features

* Add create-if-free acquire endpoint ([#548](https://github.com/grafana/crocochrome/issues/548)) ([6913408](https://github.com/grafana/crocochrome/commit/6913408170c8d0b9ebe8b3bdc847ee07129051b2))

## [0.12.12](https://github.com/grafana/crocochrome/compare/v0.12.11...v0.12.12) (2026-09-25)


### Miscellaneous Chores

* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v152.0.7977.82-r1-3.24.2 ([#563](https://github.com/grafana/crocochrome/issues/563)) ([4b46e2d](https://github.com/grafana/crocochrome/commit/4b46e2d3762c5860d16940911b385a52b30217f3))

## [0.12.11](https://github.com/grafana/crocochrome/compare/v0.12.10...v0.12.11) (2026-09-22)


### Fixes

* disable Chrome's AI Mode omnibox popup to fix headless CPU regression ([#564](https://github.com/grafana/crocochrome/issues/564)) ([d160db7](https://github.com/grafana/crocochrome/commit/d160db74d853c270f4d4a19e3533c1a296e7d30d))


### Miscellaneous Chores

* **deps:** update grafana/shared-workflows/create-github-app-token action to v1.0 ([#558](https://github.com/grafana/crocochrome/issues/558)) ([ab79edb](https://github.com/grafana/crocochrome/commit/ab79edb96040ea0e7b5d0d1bfbc5c4cf6f080b48))

## [0.12.10](https://github.com/grafana/crocochrome/compare/v0.12.9...v0.12.10) (2026-09-09)


### Miscellaneous Chores

* Update docker/setup-qemu-action digest to 1f40c72 ([#551](https://github.com/grafana/crocochrome/issues/551)) ([cb79f1a](https://github.com/grafana/crocochrome/commit/cb79f1a3a35354f0d28739daf76a2b90d625d6ac))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v152 ([#553](https://github.com/grafana/crocochrome/issues/553)) ([2e18d55](https://github.com/grafana/crocochrome/commit/2e18d555469f91a66b884cd77921a5c0627ee623))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:152.0.7977.82-r0-3.24.1 Docker digest to eea17bd ([#556](https://github.com/grafana/crocochrome/issues/556)) ([3229964](https://github.com/grafana/crocochrome/commit/32299646b847a5e0dca777929976ee5c93825b40))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.47.1 ([#557](https://github.com/grafana/crocochrome/issues/557)) ([57963bf](https://github.com/grafana/crocochrome/commit/57963bfcc44502772d8a45d791ea8181367c982a))
* Update module golang.org/x/sync to v0.23.0 ([#554](https://github.com/grafana/crocochrome/issues/554)) ([a705e9a](https://github.com/grafana/crocochrome/commit/a705e9a92fe53df645d42e97dcce14ad74d923f1))

## [0.12.9](https://github.com/grafana/crocochrome/compare/v0.12.8...v0.12.9) (2026-09-07)


### Miscellaneous Chores

* Update docker/setup-buildx-action digest to 37fe631 ([#542](https://github.com/grafana/crocochrome/issues/542)) ([21a3698](https://github.com/grafana/crocochrome/commit/21a3698c26841b4278053363cd177fc5bd6d1686))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v151 ([#543](https://github.com/grafana/crocochrome/issues/543)) ([4446d7a](https://github.com/grafana/crocochrome/commit/4446d7ae0fbd041424f251f3eb2b4d5abbd421d4))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:151.0.7922.173-r0-3.24.1 Docker digest to 1f35883 ([#547](https://github.com/grafana/crocochrome/issues/547)) ([65e521c](https://github.com/grafana/crocochrome/commit/65e521c0d80402543365b9a4d91c209f35b5e28f))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.47.0 ([#545](https://github.com/grafana/crocochrome/issues/545)) ([dfd708b](https://github.com/grafana/crocochrome/commit/dfd708bd01cdaea46af5f4ef07b8bf1849f46cd0))
* Update grafana/k6-v1 Docker tag to v1.8.1 ([#540](https://github.com/grafana/crocochrome/issues/540)) ([089ef67](https://github.com/grafana/crocochrome/commit/089ef676751a099374fc3de53323f40cafdcc89d))
* Update grafana/k6-v2 Docker tag to v2.2.0 ([#539](https://github.com/grafana/crocochrome/issues/539)) ([2b88e08](https://github.com/grafana/crocochrome/commit/2b88e088ba8c302197484d24b78969698f3bd4de))
* Update module github.com/moby/go-archive to v0.3.0 [SECURITY] ([#541](https://github.com/grafana/crocochrome/issues/541)) ([5a57581](https://github.com/grafana/crocochrome/commit/5a57581b8529aa0fed5c0f33dcf83303fa9321c7))
* Update module github.com/moby/moby/api to v1.56.0 ([#552](https://github.com/grafana/crocochrome/issues/552)) ([b93baf6](https://github.com/grafana/crocochrome/commit/b93baf65305b9cf89b527d48661228df1826847c))
* Update module github.com/prometheus/procfs to v0.22.0 ([#550](https://github.com/grafana/crocochrome/issues/550)) ([3cd1645](https://github.com/grafana/crocochrome/commit/3cd16451bfb4ecb04b316de62f4be7bc834668a7))
* Update module github.com/testcontainers/testcontainers-go to v0.44.0 ([#537](https://github.com/grafana/crocochrome/issues/537)) ([0938a0d](https://github.com/grafana/crocochrome/commit/0938a0dd55a7410a33b20e3b5dbab4835b2f41cd))
* Update module golang.org/x/crypto to v0.56.0 [SECURITY] ([#549](https://github.com/grafana/crocochrome/issues/549)) ([6c86d79](https://github.com/grafana/crocochrome/commit/6c86d791906fb0cb8e70a6a2316ee168db929169))

## [0.12.8](https://github.com/grafana/crocochrome/compare/v0.12.7...v0.12.8) (2026-08-22)


### Miscellaneous Chores

* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.46.0 ([#538](https://github.com/grafana/crocochrome/issues/538)) ([98e0155](https://github.com/grafana/crocochrome/commit/98e0155a519bf15a1e873a74c003e1470488b1fe))

## [0.12.7](https://github.com/grafana/crocochrome/compare/v0.12.6...v0.12.7) (2026-07-30)


### Miscellaneous Chores

* Update docker/login-action digest to 371161b ([#529](https://github.com/grafana/crocochrome/issues/529)) ([6735172](https://github.com/grafana/crocochrome/commit/6735172864a08948b1e236eebe80e299492cc247))
* Update docker/login-action digest to dbcb813 ([#535](https://github.com/grafana/crocochrome/issues/535)) ([5746a4e](https://github.com/grafana/crocochrome/commit/5746a4e69b031a01cdcbc3beec50e8d4c56f6e5b))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:149.0.7827.53-r0-3.23.4 Docker digest to 9f1c9c4 ([#534](https://github.com/grafana/crocochrome/issues/534)) ([7442ff1](https://github.com/grafana/crocochrome/commit/7442ff16299e668be42d92337a5bcc35614d1383))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.44.0 ([#533](https://github.com/grafana/crocochrome/issues/533)) ([1434d95](https://github.com/grafana/crocochrome/commit/1434d955019976c880f0b7d7728b476ba4be49c1))
* Update module github.com/prometheus/client_golang to v1.24.1 ([#531](https://github.com/grafana/crocochrome/issues/531)) ([5cfec97](https://github.com/grafana/crocochrome/commit/5cfec97513b2808fac085861907acf233ccce45c))
* Update module go.opentelemetry.io/otel to v1.44.0 [SECURITY] ([#530](https://github.com/grafana/crocochrome/issues/530)) ([2e376ac](https://github.com/grafana/crocochrome/commit/2e376accd7c2c819f5ab72c7eff564ee710ac57c))

## [0.12.6](https://github.com/grafana/crocochrome/compare/v0.12.5...v0.12.6) (2026-07-23)


### Miscellaneous Chores

* Update actions/checkout action to v7.0.1 ([#527](https://github.com/grafana/crocochrome/issues/527)) ([da35d26](https://github.com/grafana/crocochrome/commit/da35d268b1140e4bdee5e125a4b1632be007c0cc))
* Update actions/checkout digest to 3d3c42e ([#522](https://github.com/grafana/crocochrome/issues/522)) ([4414f73](https://github.com/grafana/crocochrome/commit/4414f73aa412d7bede80cf912e62bbbcce7d9379))
* Update docker/login-action digest to 06fb636 ([#526](https://github.com/grafana/crocochrome/issues/526)) ([3bed8fa](https://github.com/grafana/crocochrome/commit/3bed8faa203ecb929aa45c52cf12c29a2ed31807))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:149.0.7827.53-r0-3.23.4 Docker digest to 216a193 ([#524](https://github.com/grafana/crocochrome/issues/524)) ([a5e68c9](https://github.com/grafana/crocochrome/commit/a5e68c966eaafc666b5d70ce82a3c5f8e1e775ca))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:149.0.7827.53-r0-3.23.4 Docker digest to 23f3e68 ([#528](https://github.com/grafana/crocochrome/issues/528)) ([053fbf0](https://github.com/grafana/crocochrome/commit/053fbf0865fd9eb4655643ec55a8eebd5338a548))
* Update module github.com/prometheus/client_golang to v1.24.0 ([#525](https://github.com/grafana/crocochrome/issues/525)) ([babb306](https://github.com/grafana/crocochrome/commit/babb30612ee852b8cecb4efce9c03cb4fdff34e6))

## [0.12.5](https://github.com/grafana/crocochrome/compare/v0.12.4...v0.12.5) (2026-07-20)


### Fixes

* set WS proxy Host to Chromium's own host ([#520](https://github.com/grafana/crocochrome/issues/520)) ([b07e2ef](https://github.com/grafana/crocochrome/commit/b07e2ef7840208a56bb6b6202e2c3ad8fa75ef26)), closes [#519](https://github.com/grafana/crocochrome/issues/519)


### Miscellaneous Chores

* Update actions/setup-go action to v7 ([#521](https://github.com/grafana/crocochrome/issues/521)) ([69376a9](https://github.com/grafana/crocochrome/commit/69376a93a3402e238f340e5f01dcdaea23da28ca))
* Update docker/build-push-action digest to 53b7df9 ([#508](https://github.com/grafana/crocochrome/issues/508)) ([6d2a6e5](https://github.com/grafana/crocochrome/commit/6d2a6e5839e1666064b26abaed1cfa818c811505))
* Update docker/login-action digest to af1e73f ([#509](https://github.com/grafana/crocochrome/issues/509)) ([b6b84a3](https://github.com/grafana/crocochrome/commit/b6b84a34442464de680a1cac95a8ddbfc3f22b1a))
* Update docker/setup-qemu-action digest to 96fe6ef ([#506](https://github.com/grafana/crocochrome/issues/506)) ([24800dc](https://github.com/grafana/crocochrome/commit/24800dc0a19584a629ea57b7202da0052995ee03))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:149.0.7827.53-r0-3.23.4 Docker digest to 35312b0 ([#511](https://github.com/grafana/crocochrome/issues/511)) ([c3c1d92](https://github.com/grafana/crocochrome/commit/c3c1d92a525c3588c3af6009f30bea9078272a5e))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:149.0.7827.53-r0-3.23.4 Docker digest to 5b66d43 ([#518](https://github.com/grafana/crocochrome/issues/518)) ([b77c2c6](https://github.com/grafana/crocochrome/commit/b77c2c698f25e1b6f2f48ee592a57a220082e4d0))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.43.0 ([#515](https://github.com/grafana/crocochrome/issues/515)) ([8044cf9](https://github.com/grafana/crocochrome/commit/8044cf91fe8414eca842d9b4defdd9c2b179c1e0))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.43.1 ([#517](https://github.com/grafana/crocochrome/issues/517)) ([5ce54c4](https://github.com/grafana/crocochrome/commit/5ce54c4e5fae8083f2c891d38fa022c53f7342c7))
* Update grafana/k6-v2 Docker tag to v2.1.0 ([#512](https://github.com/grafana/crocochrome/issues/512)) ([9f212a0](https://github.com/grafana/crocochrome/commit/9f212a0da15858617f07afbf4f524ce32d65ea3b))
* Update module github.com/prometheus/procfs to v0.21.1 ([#513](https://github.com/grafana/crocochrome/issues/513)) ([d0350ae](https://github.com/grafana/crocochrome/commit/d0350aec898e1e606c9ca671c761002d30e0c4e9))
* Update module golang.org/x/sync to v0.22.0 ([#514](https://github.com/grafana/crocochrome/issues/514)) ([a2eb91a](https://github.com/grafana/crocochrome/commit/a2eb91ad505f5cd6ff8f9a47e6b17b800d7fe0a7))

## [0.12.4](https://github.com/grafana/crocochrome/compare/v0.12.3...v0.12.4) (2026-07-02)


### Miscellaneous Chores

* Update docker/setup-buildx-action digest to bb05f3f ([#510](https://github.com/grafana/crocochrome/issues/510)) ([add70c9](https://github.com/grafana/crocochrome/commit/add70c9acd77c305188c47ec0cbb00ed2352ac76))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.42.0 ([#504](https://github.com/grafana/crocochrome/issues/504)) ([9123185](https://github.com/grafana/crocochrome/commit/9123185f64bee376020a1424f353074efca70ddd))
* Update module github.com/prometheus/procfs to v0.21.0 ([#505](https://github.com/grafana/crocochrome/issues/505)) ([1040b7a](https://github.com/grafana/crocochrome/commit/1040b7ac3b71cd431f5d6232657193e166ad4e81))

## [0.12.3](https://github.com/grafana/crocochrome/compare/v0.12.2...v0.12.3) (2026-06-26)


### Miscellaneous Chores

* Update actions/setup-go digest to 924ae3a ([#503](https://github.com/grafana/crocochrome/issues/503)) ([70c63e8](https://github.com/grafana/crocochrome/commit/70c63e8de26172f59040fe3393bb3fe924c0ff81))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:149.0.7827.53-r0-3.23.4 Docker digest to d6d6a5d ([#502](https://github.com/grafana/crocochrome/issues/502)) ([e957a84](https://github.com/grafana/crocochrome/commit/e957a8485d5c27e868e16b271771667ecd38693d))
* Update module github.com/moby/moby/api to v1.55.0 ([#499](https://github.com/grafana/crocochrome/issues/499)) ([757de29](https://github.com/grafana/crocochrome/commit/757de2906b88e6b0a490b89a0c2ff8249bde7424))
* Update testcontainers-go monorepo to v0.43.0 ([#500](https://github.com/grafana/crocochrome/issues/500)) ([be6e677](https://github.com/grafana/crocochrome/commit/be6e67716a543d9b5e9dc46d37ad04eb6f72873b))

## [0.12.2](https://github.com/grafana/crocochrome/compare/v0.12.1...v0.12.2) (2026-06-22)


### Miscellaneous Chores

* **deps:** update grafana/shared-workflows/validate-renovate-config action to v0.1.4 ([c375dfd](https://github.com/grafana/crocochrome/commit/c375dfded595f7c8ad06028fa4ea2709ed811522))
* Update actions/checkout action to v7 ([#498](https://github.com/grafana/crocochrome/issues/498)) ([4894c6a](https://github.com/grafana/crocochrome/commit/4894c6a7f4578cdd758a646407406adb69f4b030))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v149 ([511a84b](https://github.com/grafana/crocochrome/commit/511a84b0e9658a21fe59f89bdd820e8649ddc0c0))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.41.0 ([9c68916](https://github.com/grafana/crocochrome/commit/9c6891627de378d01ad7302a42fa1269e6471823))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.41.1 ([2d91918](https://github.com/grafana/crocochrome/commit/2d91918164f8893222ad4be10b16e40e735c53b1))
* Update grafana/k6-v1 Docker tag to v1.8.0 ([6a11e28](https://github.com/grafana/crocochrome/commit/6a11e285ac89723f7f43bdfa2a6b8ec42515435d))

## [0.12.1](https://github.com/grafana/crocochrome/compare/v0.12.0...v0.12.1) (2026-06-10)


### Fixes

* Add architecture docs ([7b502e7](https://github.com/grafana/crocochrome/commit/7b502e7d903ff61dcead4f04cb4d1247654beb04))


### Miscellaneous Chores

* **deps:** update grafana/shared-workflows/create-github-app-token action to v0.3.1 ([3943841](https://github.com/grafana/crocochrome/commit/39438412941d3d8fd63f1da05f842f569d03e26c))
* **renovate:** Fix renovate k6 version upgrades ([#484](https://github.com/grafana/crocochrome/issues/484)) ([cba10e8](https://github.com/grafana/crocochrome/commit/cba10e8e9f15e06e24b5fc32d4267309af2061b8))
* Update actions/checkout action to v6.0.3 ([16e9b6c](https://github.com/grafana/crocochrome/commit/16e9b6c10f136bdd3331e072083f182b60333cd1))
* Update actions/checkout digest to df4cb1c ([8a68995](https://github.com/grafana/crocochrome/commit/8a68995de067cedbe4e73cd837fa9ac7ab0d2a9e))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:148.0.7778.178-r0-3.23.4 Docker digest to 5a54c7f ([3eeec51](https://github.com/grafana/crocochrome/commit/3eeec51064521512397cf600c7f03651b60efe64))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:148.0.7778.178-r0-3.23.4 Docker digest to 6bafeee ([8d14850](https://github.com/grafana/crocochrome/commit/8d14850c4f3527463459c5c39b45cfc4f8971dd6))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.40.1 ([3d03c35](https://github.com/grafana/crocochrome/commit/3d03c35ea402b1ed8cd4e63ee52bb7e784f40410))
* Update module golang.org/x/sync to v0.21.0 ([b9c9909](https://github.com/grafana/crocochrome/commit/b9c99099c20ce8d08d5653122b604218a5ea3d93))

## [0.12.0](https://github.com/grafana/crocochrome/compare/v0.11.1...v0.12.0) (2026-06-02)


### Features

* Support k6 v2 in integration tests ([#457](https://github.com/grafana/crocochrome/issues/457)) ([04d753f](https://github.com/grafana/crocochrome/commit/04d753f50b4c61e527fbdb60f090d3532a50c5a1))


### Fixes

* Collect OOM kill counts _before_ launching Chromium ([7455618](https://github.com/grafana/crocochrome/commit/74556187224691db31558a4162af303035ea7a19))
* Migrate workflows to NOT use get-vault-secrets ([592fae0](https://github.com/grafana/crocochrome/commit/592fae0904959f86ab51fa7a6ffa75d640504e01))
* **release-please:** Add id-token to permissions ([#464](https://github.com/grafana/crocochrome/issues/464)) ([17cd106](https://github.com/grafana/crocochrome/commit/17cd1065c7c2bd89dd0db81446087d60583a0ee1))
* Remove renovate-approver workflow ([#462](https://github.com/grafana/crocochrome/issues/462)) ([76167a8](https://github.com/grafana/crocochrome/commit/76167a87c129e9c81ffe16deea10dfb1fc727a74))
* Update manifest-file name ([#465](https://github.com/grafana/crocochrome/issues/465)) ([9c9ab9b](https://github.com/grafana/crocochrome/commit/9c9ab9bc7c0c8cce6af95886034e3a2fba04687c))


### Miscellaneous Chores

* **deps:** update grafana/shared-workflows/create-github-app-token action to v0.2.3 ([954e06c](https://github.com/grafana/crocochrome/commit/954e06c730cd86c7069f55fecf68d23ae5d2666a))
* **deps:** update grafana/shared-workflows/create-github-app-token action to v0.3.0 ([06ca2bb](https://github.com/grafana/crocochrome/commit/06ca2bbdb5aa4354a2e154ec36116f7147d3e1f5))
* **deps:** update grafana/shared-workflows/validate-renovate-config action to v0.1.3 ([b2d4c29](https://github.com/grafana/crocochrome/commit/b2d4c29ebc49396e06a92e23a64fe68f72750fa4))
* Update actions/create-github-app-token digest to bcd2ba4 ([ef6d3c3](https://github.com/grafana/crocochrome/commit/ef6d3c3999298ffe0fdc7edb57cd002a3bde6235))
* Update chromium-swiftshader-alpine to v148.0.7778.178-r0-3.23.4 ([#468](https://github.com/grafana/crocochrome/issues/468)) ([e053cab](https://github.com/grafana/crocochrome/commit/e053cabfcfee567b30f58fa89bf594ca8b623d88))
* Update docker/build-push-action digest to f9f3042 ([255908d](https://github.com/grafana/crocochrome/commit/255908d8ab33b761d587e920c52a292d3a40c042))
* Update docker/login-action digest to 650006c ([98864c4](https://github.com/grafana/crocochrome/commit/98864c4459ce37c90e3fbc4e00a4d6564a953325))
* Update docker/setup-buildx-action digest to d7f5e7f ([612f4a7](https://github.com/grafana/crocochrome/commit/612f4a7cae28750770d75949badff00ee67d0794))
* Update docker/setup-qemu-action digest to 0611638 ([160112e](https://github.com/grafana/crocochrome/commit/160112e17349f2589a164e2bda13442faea4fef1))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:148.0.7778.178-r0-3.23.4 Docker digest to 2252e0a ([298bd5e](https://github.com/grafana/crocochrome/commit/298bd5ef98b8835a61dcd6fdec59bade2a782c9e))
* Update module github.com/moby/moby/api to v1.54.2 ([b793383](https://github.com/grafana/crocochrome/commit/b79338371f6629e941504900afa1a2ad63765b20))
* Update module github.com/prometheus/procfs to v0.20.1 ([27a4455](https://github.com/grafana/crocochrome/commit/27a4455455aa4c69c20cbe1d0493d7d6f2022b25))
* Update module go.opentelemetry.io/otel/sdk to v1.43.0 ([#460](https://github.com/grafana/crocochrome/issues/460)) ([755ed03](https://github.com/grafana/crocochrome/commit/755ed031586d16beb4c5b14b66c28377cfff26c6))
* Update module golang.org/x/crypto to v0.52.0 [SECURITY] ([#469](https://github.com/grafana/crocochrome/issues/469)) ([937161a](https://github.com/grafana/crocochrome/commit/937161ab00946e4695706089126c13bd9cb58ca0))

## [0.11.1](https://github.com/grafana/crocochrome/compare/v0.11.0...v0.11.1) (2026-05-11)


### Miscellaneous Chores

* **deps:** update grafana/shared-workflows/get-vault-secrets action to v1.3.2 ([#450](https://github.com/grafana/crocochrome/issues/450)) ([d3e6c6f](https://github.com/grafana/crocochrome/commit/d3e6c6f733049276a25cf55bfc3baaade73ea349))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.37.1 ([#448](https://github.com/grafana/crocochrome/issues/448)) ([29e5dcc](https://github.com/grafana/crocochrome/commit/29e5dcc9ef8b4820ee3a1233e7e7e39c6a63931c))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.38.0 ([#453](https://github.com/grafana/crocochrome/issues/453)) ([d1904bb](https://github.com/grafana/crocochrome/commit/d1904bbf40d6b5ad2fd375ae0a62555ac8da1844))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.38.1 ([#455](https://github.com/grafana/crocochrome/issues/455)) ([6d7e5ad](https://github.com/grafana/crocochrome/commit/6d7e5ad8307b73d6fba520479decd27b98b352c5))
* Update googleapis/release-please-action action to v5 ([#445](https://github.com/grafana/crocochrome/issues/445)) ([199e070](https://github.com/grafana/crocochrome/commit/199e0700631cd0bba8b6519848946dea99a2f21e))

## [0.11.0](https://github.com/grafana/crocochrome/compare/v0.10.3...v0.11.0) (2026-05-01)


### Features

* Chromium memory observability via kernel accounting ([#446](https://github.com/grafana/crocochrome/issues/446)) ([bdf3a5c](https://github.com/grafana/crocochrome/commit/bdf3a5ce27011617e9e298fe3e14d719a6b522a1))

## [0.10.3](https://github.com/grafana/crocochrome/compare/v0.10.2...v0.10.3) (2026-04-24)


### Fixes

* Clean up dependency management ([#439](https://github.com/grafana/crocochrome/issues/439)) ([17c3057](https://github.com/grafana/crocochrome/commit/17c305764b4810cc50a033dcda147fead68157a5))


### Miscellaneous Chores

* **deps:** update grafana/shared-workflows/get-vault-secrets action to v1.3.1 ([#441](https://github.com/grafana/crocochrome/issues/441)) ([dbf6050](https://github.com/grafana/crocochrome/commit/dbf60500f8823465744723978e86031471a335d9))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v147 ([#437](https://github.com/grafana/crocochrome/issues/437)) ([3b9df4b](https://github.com/grafana/crocochrome/commit/3b9df4b9a6d18684449dcf6a9d2611cf29508f34))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v147.0.7727.101-r0-3.23.4 ([#442](https://github.com/grafana/crocochrome/issues/442)) ([90c8bdc](https://github.com/grafana/crocochrome/commit/90c8bdc0910d7a7c576a10d67252ccedd45d2a0c))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.37.0 ([#443](https://github.com/grafana/crocochrome/issues/443)) ([548ad91](https://github.com/grafana/crocochrome/commit/548ad919bad9f6089a08f5fd2693a614371d74f8))

## [0.10.2](https://github.com/grafana/crocochrome/compare/v0.10.1...v0.10.2) (2026-04-16)


### Miscellaneous Chores

* Update actions/create-github-app-token digest to 1b10c78 ([0dbe50b](https://github.com/grafana/crocochrome/commit/0dbe50b801c97f62ae9c9375c8b3e696a9d05350))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:146.0.7680.177-r0-3.23.3 Docker digest to e8d7cd1 ([#429](https://github.com/grafana/crocochrome/issues/429)) ([ee73128](https://github.com/grafana/crocochrome/commit/ee73128672f6a95737a10a911e900adca755d2e4))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.36.0 ([#435](https://github.com/grafana/crocochrome/issues/435)) ([987a68c](https://github.com/grafana/crocochrome/commit/987a68c5a5a82e466b847e1fb86cd7e84d00ca45))
* Update googleapis/release-please-action digest to 5c625bf ([ebdcfdc](https://github.com/grafana/crocochrome/commit/ebdcfdc6b899d693dd6e947f3908c6f39d8242de))
* Update module github.com/testcontainers/testcontainers-go to v0.42.0 ([94aa313](https://github.com/grafana/crocochrome/commit/94aa313ac56d284ebde3e56aec80426a1a2e7f53))
* Update module golang.org/x/sync to v0.20.0 ([#413](https://github.com/grafana/crocochrome/issues/413)) ([16c6ee6](https://github.com/grafana/crocochrome/commit/16c6ee665164f114393f9959f55aeec1e1a36009))

## [0.10.1](https://github.com/grafana/crocochrome/compare/v0.10.0...v0.10.1) (2026-04-13)


### Fixes

* Move packages to internal/ and overhaul build system ([#423](https://github.com/grafana/crocochrome/issues/423)) ([d544525](https://github.com/grafana/crocochrome/commit/d544525d74f374f8c789fd011456e41396b8fd80))


### Miscellaneous Chores

* Update actions/create-github-app-token action to v3 ([#421](https://github.com/grafana/crocochrome/issues/421)) ([362fce1](https://github.com/grafana/crocochrome/commit/362fce162648220c9d9411a0f47fc505c8184079))
* Update actions/create-github-app-token digest to fee1f7d ([#416](https://github.com/grafana/crocochrome/issues/416)) ([127d88a](https://github.com/grafana/crocochrome/commit/127d88a876b9dde9092e49323e86ec569e79842b))
* Update actions/setup-go digest to 4a36011 ([64bc657](https://github.com/grafana/crocochrome/commit/64bc6576798c21f5521f7248c9be032c546f5c39))
* Update docker/build-push-action action to v7 ([#414](https://github.com/grafana/crocochrome/issues/414)) ([019f92b](https://github.com/grafana/crocochrome/commit/019f92b575bbb73c13c549a570fef2c56c3ade26))
* Update docker/build-push-action digest to bcafcac ([#428](https://github.com/grafana/crocochrome/issues/428)) ([3eb69dc](https://github.com/grafana/crocochrome/commit/3eb69dcd1bbd63412a341aaf174e9eaaee9f4c8e))
* Update docker/login-action action to v4 ([e0e6e87](https://github.com/grafana/crocochrome/commit/e0e6e87fcf41b2ff4ca53f223025e5536af6d891))
* Update docker/setup-buildx-action action to v4 ([#412](https://github.com/grafana/crocochrome/issues/412)) ([73fcfd5](https://github.com/grafana/crocochrome/commit/73fcfd5cfb85fdb776ab4a7f7aa295ee75e05e40))
* Update docker/setup-qemu-action action to v4 ([454bb1d](https://github.com/grafana/crocochrome/commit/454bb1da212c59fb3ca36e9fc38f1b855cc263ab))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v146 ([#422](https://github.com/grafana/crocochrome/issues/422)) ([1bc8933](https://github.com/grafana/crocochrome/commit/1bc8933426d9dbb033fc354025cabe284e5cb3ca))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:144.0.7559.132-r3-3.23.3 Docker digest to d7a190a ([7b3ebe7](https://github.com/grafana/crocochrome/commit/7b3ebe71d037a6b01b921c52c00c9c93edbebc29))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.34.0 ([7f23a01](https://github.com/grafana/crocochrome/commit/7f23a015b54256c74a62d290d0451eed4a7faa6f))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.35.0 ([#424](https://github.com/grafana/crocochrome/issues/424)) ([2ee6350](https://github.com/grafana/crocochrome/commit/2ee63507402be750626f84c839ab9c80d2e60bdc))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.35.1 ([#427](https://github.com/grafana/crocochrome/issues/427)) ([bc60cc3](https://github.com/grafana/crocochrome/commit/bc60cc36d82b33452b13ece99c0c42014e838276))
* Update grafana/k6 Docker tag to v1.7.1 ([159fd27](https://github.com/grafana/crocochrome/commit/159fd278aff5ad1602d5ee18fc4b27b1aa40bedd))
* Update grafana/sm-renovate digest to 7da70f0 ([1a28e43](https://github.com/grafana/crocochrome/commit/1a28e430081534b49ba087be9b059822b4c20ab8))
* Update module github.com/testcontainers/testcontainers-go to v0.41.0 ([#415](https://github.com/grafana/crocochrome/issues/415)) ([2a27792](https://github.com/grafana/crocochrome/commit/2a277920933710f2e47fb72d641d1eef4fcf6ad2))
* Update module golang.org/x/net to v0.51.0 [SECURITY] ([#431](https://github.com/grafana/crocochrome/issues/431)) ([14ed9a3](https://github.com/grafana/crocochrome/commit/14ed9a314a622e3ed1cf58b29194483200b4b6d6))
* Update module google.golang.org/grpc to v1.79.3 [SECURITY] ([#430](https://github.com/grafana/crocochrome/issues/430)) ([a62bb16](https://github.com/grafana/crocochrome/commit/a62bb16372ac6cb5bb2607b4605756c7d50fe4cf))

## [0.10.0](https://github.com/grafana/crocochrome/compare/v0.9.6...v0.10.0) (2026-03-10)


### Features

* Update /session endpoint to accept metadata ([#401](https://github.com/grafana/crocochrome/issues/401)) ([f1b0ab3](https://github.com/grafana/crocochrome/commit/f1b0ab30525fa21f82ef13473dc59741bae3af57))


### Miscellaneous Chores

* Update actions/setup-go digest to 4b73464 ([7cc4c43](https://github.com/grafana/crocochrome/commit/7cc4c43eaa092a0e20e1b75f7579318a6fd6384d))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v144.0.7559.132-r3-3.23.3 ([4618168](https://github.com/grafana/crocochrome/commit/461816810dc1f86970784535809c2b621c3b5bea))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.33.0 ([2d0720c](https://github.com/grafana/crocochrome/commit/2d0720c43efd1fde17e02586dbadcab7f9377e69))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.33.1 ([c0dde47](https://github.com/grafana/crocochrome/commit/c0dde47b28479543383631dc0b74834679cdea0d))
* Update grafana/sm-renovate digest to 0a18a54 ([18b1031](https://github.com/grafana/crocochrome/commit/18b1031bde17efeaa663fad9420cb95c135a2277))
* Update module go.opentelemetry.io/otel/sdk to v1.40.0 [SECURITY] ([#400](https://github.com/grafana/crocochrome/issues/400)) ([fd1292c](https://github.com/grafana/crocochrome/commit/fd1292c69f2aca80ebdf4d916395db518fa00711))

## [0.9.6](https://github.com/grafana/crocochrome/compare/v0.9.5...v0.9.6) (2026-02-23)


### Miscellaneous Chores

* Update docker/build-push-action digest to 10e90e3 ([35d66f4](https://github.com/grafana/crocochrome/commit/35d66f4aa172f023a2ac1be0e7c5b16c8bd3dbd1))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v144 ([e9daace](https://github.com/grafana/crocochrome/commit/e9daacef8ea1e28739c7c44f8bd920a6d47ddc18))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:144.0.7559.132-r1-3.23.3 Docker digest to de95a81 ([573962a](https://github.com/grafana/crocochrome/commit/573962afa87a669f8b2e881e4e1b0896c7f79677))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.32.0 ([2569cbe](https://github.com/grafana/crocochrome/commit/2569cbe91065f6691132674603f29c5efe2a360d))
* Update grafana/sm-renovate digest to 1adfd3f ([ac0d776](https://github.com/grafana/crocochrome/commit/ac0d77659daf5e6ae260dd23bc0e8276f26e136c))

## [0.9.5](https://github.com/grafana/crocochrome/compare/v0.9.4...v0.9.5) (2026-02-16)


### Miscellaneous Chores

* Update docker/build-push-action digest to 601a80b ([cc54264](https://github.com/grafana/crocochrome/commit/cc54264444aaa4a6e95f96fa7eceb6537e313079))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.30.0 ([2941e96](https://github.com/grafana/crocochrome/commit/2941e96b1df12b027ff1eed23554d701f18f4a28))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.31.1 ([56ef474](https://github.com/grafana/crocochrome/commit/56ef4743cea0c3b66beade595eef5906bee255b7))
* Update grafana/k6 Docker tag to v1.6.0 ([c2c2027](https://github.com/grafana/crocochrome/commit/c2c20273644ce004e1e0ea7c97510c4d7b381e46))
* Update grafana/k6 Docker tag to v1.6.1 ([40caba0](https://github.com/grafana/crocochrome/commit/40caba0aa4f83ee7d41c752594a107850bc52cc9))
* Update grafana/sm-renovate digest to f029a98 ([e6f5b81](https://github.com/grafana/crocochrome/commit/e6f5b816532ace595ba6a9150366b9080e3a3e0c))

## [0.9.4](https://github.com/grafana/crocochrome/compare/v0.9.3...v0.9.4) (2026-02-04)


### Miscellaneous Chores

* Update actions/checkout action to v6.0.2 ([27989e6](https://github.com/grafana/crocochrome/commit/27989e69a82cecebc9875a81712cf56662e26a9f))
* Update actions/checkout digest to de0fac2 ([44c8e30](https://github.com/grafana/crocochrome/commit/44c8e30963b775314ce152abfb08cd5abc7c064a))
* Update docker/login-action digest to c94ce9f ([d98a957](https://github.com/grafana/crocochrome/commit/d98a957ea295741a53583da410968d44077890ee))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:143.0.7499.169-r0-3.23.2 Docker digest to 304cadc ([4b33d0e](https://github.com/grafana/crocochrome/commit/4b33d0e547c6b310da353d3d54ce5eda24331cba))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:143.0.7499.169-r0-3.23.2 Docker digest to 4c106aa ([18f2448](https://github.com/grafana/crocochrome/commit/18f24482575a3d27396a6a79d8e599f4bbcb413e))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.28.2 ([#375](https://github.com/grafana/crocochrome/issues/375)) ([8095d1a](https://github.com/grafana/crocochrome/commit/8095d1a9bb089ff138ef85eff7ccc10af4873bf7))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.28.4 ([5022e87](https://github.com/grafana/crocochrome/commit/5022e8710b845540b32a8c79bc7354832b89d9fa))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.29.0 ([c734924](https://github.com/grafana/crocochrome/commit/c734924aaaa8ad7ab492d7d6457d9ebacb670d7e))
* Update grafana/sm-renovate digest to 3d955ac ([356751f](https://github.com/grafana/crocochrome/commit/356751fd71da51ae957f77f1e5e2b418621247bf))
* Update grafana/sm-renovate digest to 8dbe4a6 ([8ef934e](https://github.com/grafana/crocochrome/commit/8ef934e982eb4d4f4e83e6b5ab6262d45c111933))
* Update grafana/sm-renovate digest to c76605f ([2911df5](https://github.com/grafana/crocochrome/commit/2911df568c1d9f612685660e7cc13428c582aea3))

## [0.9.3](https://github.com/grafana/crocochrome/compare/v0.9.2...v0.9.3) (2026-01-19)


### Miscellaneous Chores

* Update actions/setup-go digest to 7a3fe6c ([8dabb68](https://github.com/grafana/crocochrome/commit/8dabb681d18ba7e50355f689211283753cd23d57))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v143 ([98e5bf1](https://github.com/grafana/crocochrome/commit/98e5bf19c786d8deffaeddf37453fccb67646ee7))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:143.0.7499.169-r0-3.23.2 Docker digest to 81a1f77 ([330b681](https://github.com/grafana/crocochrome/commit/330b681466ab254270709de64fd004aae324538f))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.28.1 ([#371](https://github.com/grafana/crocochrome/issues/371)) ([a030298](https://github.com/grafana/crocochrome/commit/a0302984ab3fc7541bbd1bf9d8136ab1dd8f508d))
* Update grafana/sm-renovate digest to 65e21a2 ([#367](https://github.com/grafana/crocochrome/issues/367)) ([7ebccdb](https://github.com/grafana/crocochrome/commit/7ebccdb1f4c6de414b5684c58e85849ccf815d9f))

## [0.9.2](https://github.com/grafana/crocochrome/compare/v0.9.1...v0.9.2) (2026-01-12)


### Miscellaneous Chores

* Update docker/setup-buildx-action digest to 8d2750c ([#361](https://github.com/grafana/crocochrome/issues/361)) ([2f62a3b](https://github.com/grafana/crocochrome/commit/2f62a3b2234a29994d12d9e7a02bb88ed0bbf88a))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:142.0.7444.59-r0-3.22.2 Docker digest to fa55b08 ([#362](https://github.com/grafana/crocochrome/issues/362)) ([ba1a838](https://github.com/grafana/crocochrome/commit/ba1a83817d73d1fabea8f4325001706eee3c9a80))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.28.0 ([#368](https://github.com/grafana/crocochrome/issues/368)) ([82ed6c0](https://github.com/grafana/crocochrome/commit/82ed6c0184210f2cdd6a5dcc769a9b09edba7c92))
* Update grafana/k6 Docker tag to v1.5.0 ([88c375b](https://github.com/grafana/crocochrome/commit/88c375b5152d3c9a526b305b212fed6d1d629dfc))
* Update grafana/sm-renovate digest to 0840b31 ([97123cc](https://github.com/grafana/crocochrome/commit/97123cc7a010c7a81e0850466d9d43a9d875c2d7))
* Update grafana/sm-renovate digest to 6efa951 ([#363](https://github.com/grafana/crocochrome/issues/363)) ([215e2a4](https://github.com/grafana/crocochrome/commit/215e2a450cdd87d889083cfda9d17d71fa4c52de))

## [0.9.1](https://github.com/grafana/crocochrome/compare/v0.9.0...v0.9.1) (2025-12-11)


### Miscellaneous Chores

* Update module golang.org/x/sync to v0.19.0 ([#359](https://github.com/grafana/crocochrome/issues/359)) ([d8eda3b](https://github.com/grafana/crocochrome/commit/d8eda3b79442c8a9503bb0b7ceb8c64ac0137868))

## [0.9.0](https://github.com/grafana/crocochrome/compare/v0.8.1...v0.9.0) (2025-12-09)


### Features

* implement Supervisor.Wait to allow waiting for ongoing sessions ([733e57c](https://github.com/grafana/crocochrome/commit/733e57c1afc08416999edd1d8106a0e8d1fcf29d))
* wait for open sessions after receiving signal ([43000c3](https://github.com/grafana/crocochrome/commit/43000c3befbf888eb253076582de2858f0bfd87b))


### Miscellaneous Chores

* add integration test for graceful SIGTERM handling ([39c238b](https://github.com/grafana/crocochrome/commit/39c238b2d43eab3883aa15e7f4d20a0876b67a58))
* ci: cache container build to GHA ([012c2ac](https://github.com/grafana/crocochrome/commit/012c2ac92878ceacb1d253bdbf77f8e6ff6f973a))
* clarify log ([0246eac](https://github.com/grafana/crocochrome/commit/0246eac9613aef10a497b15b3c59510332e9e9e8))
* clarify the cleanup goroutine is waiting for context ([ac7327e](https://github.com/grafana/crocochrome/commit/ac7327e98562908f3e76d7f66550042a79ae5c72))
* Update actions/checkout action to v5.0.1 ([#345](https://github.com/grafana/crocochrome/issues/345)) ([9f87ce2](https://github.com/grafana/crocochrome/commit/9f87ce2252b71a293dac830ebeec1271fbb838f1))
* Update actions/checkout action to v6 ([#351](https://github.com/grafana/crocochrome/issues/351)) ([f8d036f](https://github.com/grafana/crocochrome/commit/f8d036fbb2fd4ceb9434a08edef92f988f64b62e))
* Update actions/checkout action to v6.0.1 ([#357](https://github.com/grafana/crocochrome/issues/357)) ([0de5f90](https://github.com/grafana/crocochrome/commit/0de5f9044593184d25189d2e09b4da37f2816a0e))
* Update actions/checkout digest to 8e8c483 ([#356](https://github.com/grafana/crocochrome/issues/356)) ([c3385f2](https://github.com/grafana/crocochrome/commit/c3385f2fcbdc53d985acabeb8e672464b7bc95ce))
* Update actions/checkout digest to 93cb6ef ([#343](https://github.com/grafana/crocochrome/issues/343)) ([c19e393](https://github.com/grafana/crocochrome/commit/c19e393c3df3587170703c416ad8b920e0f4e34d))
* Update actions/create-github-app-token digest to 29824e6 ([#358](https://github.com/grafana/crocochrome/issues/358)) ([cbd42d3](https://github.com/grafana/crocochrome/commit/cbd42d392c953c37a0bb04338d25d5baaf1511db))
* Update actions/create-github-app-token digest to 7e473ef ([#350](https://github.com/grafana/crocochrome/issues/350)) ([6dc6dff](https://github.com/grafana/crocochrome/commit/6dc6dffda07b9fc1c2a3731086589137c4ed0a8b))
* Update actions/setup-go digest to 4dc6199 ([#348](https://github.com/grafana/crocochrome/issues/348)) ([c8df201](https://github.com/grafana/crocochrome/commit/c8df2011b6952f17db00db550fc4517eff88728a))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:142.0.7444.59-r0-3.22.2 Docker digest to 2e68718 ([#354](https://github.com/grafana/crocochrome/issues/354)) ([eb60721](https://github.com/grafana/crocochrome/commit/eb60721f2c1d2b6f89fd35143eaca74a584d1157))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:142.0.7444.59-r0-3.22.2 Docker digest to 4bfff84 ([#346](https://github.com/grafana/crocochrome/issues/346)) ([61623f7](https://github.com/grafana/crocochrome/commit/61623f7446129abb077b8adec47b683d4f94ff06))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:142.0.7444.59-r0-3.22.2 Docker digest to 5dcd595 ([#336](https://github.com/grafana/crocochrome/issues/336)) ([ca56a36](https://github.com/grafana/crocochrome/commit/ca56a36c12f382988d873d889ce7e6f04336c819))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.23.0 ([#338](https://github.com/grafana/crocochrome/issues/338)) ([a6d93a8](https://github.com/grafana/crocochrome/commit/a6d93a85f02487d919e6fe3465bdce8d8d249947))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.23.1 ([#349](https://github.com/grafana/crocochrome/issues/349)) ([b39c7c0](https://github.com/grafana/crocochrome/commit/b39c7c0ec7ac16b6495fe1c217fa7f392df4a3ef))
* Update grafana/k6 Docker tag to v1.4.0 ([#342](https://github.com/grafana/crocochrome/issues/342)) ([56ad26b](https://github.com/grafana/crocochrome/commit/56ad26b1436195d001842f8bcb281558a1ad0a42))
* Update grafana/k6 Docker tag to v1.4.2 ([9ebeca1](https://github.com/grafana/crocochrome/commit/9ebeca114fb4e18ace6395619ee62ab55e7f3010))
* Update grafana/sm-renovate digest to 3750fcb ([#337](https://github.com/grafana/crocochrome/issues/337)) ([3a26b0a](https://github.com/grafana/crocochrome/commit/3a26b0ac7e64f3d8eb4d71f8570fa3ab2c6942a5))
* Update grafana/sm-renovate digest to 5386ced ([#344](https://github.com/grafana/crocochrome/issues/344)) ([b9fbee2](https://github.com/grafana/crocochrome/commit/b9fbee2e2c935564f3900a440125a760c5e0eef5))
* Update module golang.org/x/crypto to v0.45.0 [SECURITY] ([#347](https://github.com/grafana/crocochrome/issues/347)) ([a0f4442](https://github.com/grafana/crocochrome/commit/a0f4442dcde159fc2edbaff1ac42d875543f39dd))

## [0.8.1](https://github.com/grafana/crocochrome/compare/v0.8.0...v0.8.1) (2025-11-10)


### Miscellaneous Chores

* Update docker/setup-qemu-action digest to c7c5346 ([426102f](https://github.com/grafana/crocochrome/commit/426102faec465fbf2ed035b88a06cadf2a0dedfa))
* Update module github.com/testcontainers/testcontainers-go to v0.40.0 ([a655a9f](https://github.com/grafana/crocochrome/commit/a655a9fb132427ef737f86b8e2083a047e3ded32))

## [0.8.0](https://github.com/grafana/crocochrome/compare/v0.7.3...v0.8.0) (2025-11-04)


### Features

* Enable SwANGLE for WebGL support ([#331](https://github.com/grafana/crocochrome/issues/331)) ([e11cd81](https://github.com/grafana/crocochrome/commit/e11cd81f2041c82811d3adadc4cc4dbab026a891))


### Miscellaneous Chores

* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v142 ([812983d](https://github.com/grafana/crocochrome/commit/812983dd31df1e23d2d7749a272dbc239d2d342a))

## [0.7.3](https://github.com/grafana/crocochrome/compare/v0.7.2...v0.7.3) (2025-10-31)


### Miscellaneous Chores

* internal/version: remove leftover print statement ([42dad05](https://github.com/grafana/crocochrome/commit/42dad05942c2abb30154870c5b709b15c2afeaa7))
* metrics: add info gauges in a dedicated function ([eb74cbc](https://github.com/grafana/crocochrome/commit/eb74cbc589a3e918d94c6cdaa9d3ce43837a43ab))

## [0.7.2](https://github.com/grafana/crocochrome/compare/v0.7.1...v0.7.2) (2025-10-31)


### Miscellaneous Chores

* fix build tree seen dirty by Go due to .dockerignore ([c34ce22](https://github.com/grafana/crocochrome/commit/c34ce22e048830af499a53dc4cdc742d32f92685))
* remove useless comment ([d7b6441](https://github.com/grafana/crocochrome/commit/d7b6441ce3b29d78fa3ce292ec4b49a5cf38a536))

## [0.7.1](https://github.com/grafana/crocochrome/compare/v0.7.0...v0.7.1) (2025-10-31)


### Miscellaneous Chores

* ci: run publish-container workflow with file context ([5e19e48](https://github.com/grafana/crocochrome/commit/5e19e4825a73d932c1ddbafc526f5a7105c24484)), closes [#320](https://github.com/grafana/crocochrome/issues/320)
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v141.0.7390.122-r0-3.22.2 ([42c2faf](https://github.com/grafana/crocochrome/commit/42c2faff86b9954afcc47786f562b07e1db2dacc))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.22.0 ([#318](https://github.com/grafana/crocochrome/issues/318)) ([9a3688d](https://github.com/grafana/crocochrome/commit/9a3688de79831f294eb57aad52adf8ae7d7d9053))

## [0.7.0](https://github.com/grafana/crocochrome/compare/v0.6.13...v0.7.0) (2025-10-30)


### Features

* Emit sm_crocochrome_info metric with vcs labels ([#315](https://github.com/grafana/crocochrome/issues/315)) ([5b3a9f8](https://github.com/grafana/crocochrome/commit/5b3a9f884b962420f4ac9299cc60e2ebfb296383))

## [0.6.13](https://github.com/grafana/crocochrome/compare/v0.6.12...v0.6.13) (2025-10-24)


### Miscellaneous Chores

* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v141.0.7390.107-r0-3.22.2 ([161badf](https://github.com/grafana/crocochrome/commit/161badf03ed3915aa918aa5adea66992cbae510f))
* Update googleapis/release-please-action digest to 16a9c90 ([a933668](https://github.com/grafana/crocochrome/commit/a93366870e0aa47ce6e7547d5ef7241cfcbb28f8))
* Update grafana/sm-renovate digest to e4d1d1f ([#309](https://github.com/grafana/crocochrome/issues/309)) ([9aa6f25](https://github.com/grafana/crocochrome/commit/9aa6f2586e55d1fec8ae3c8a82330bb383ecc420))

## [0.6.12](https://github.com/grafana/crocochrome/compare/v0.6.11...v0.6.12) (2025-10-15)


### Miscellaneous Chores

* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v141 ([#304](https://github.com/grafana/crocochrome/issues/304)) ([8fe7c9e](https://github.com/grafana/crocochrome/commit/8fe7c9e158f1d28fc1721e2e4df2cad2365f3508))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v141.0.7390.76-r0-3.22.2 ([d595943](https://github.com/grafana/crocochrome/commit/d595943f93b9f783a049252d6650a54eccf47fed))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:140.0.7339.207-r0-3.22.1 Docker digest to 44e30e6 ([#300](https://github.com/grafana/crocochrome/issues/300)) ([ba5a02f](https://github.com/grafana/crocochrome/commit/ba5a02f756a5fc9f90b2d0e7087766c99d33e6d0))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:141.0.7390.54-r0-3.22.1 Docker digest to 3229c2a ([cd102fa](https://github.com/grafana/crocochrome/commit/cd102fadabbad5df33af4add3ac2fad348ceb696))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.21.1 ([e4d7a08](https://github.com/grafana/crocochrome/commit/e4d7a084c8920fdc684de3ed52562d4158a14a9c))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.21.2 ([#306](https://github.com/grafana/crocochrome/issues/306)) ([af79c8f](https://github.com/grafana/crocochrome/commit/af79c8fd522cc772365fc0b84d14dde15c1b03f5))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.21.3 ([#308](https://github.com/grafana/crocochrome/issues/308)) ([6e87ac4](https://github.com/grafana/crocochrome/commit/6e87ac49066105f95982ea357554497fb194673a))
* Update grafana/sm-renovate digest to f9f7c9f ([#302](https://github.com/grafana/crocochrome/issues/302)) ([7cd9ea7](https://github.com/grafana/crocochrome/commit/7cd9ea7dd4a91866c6d440e8675bd032ce0e3ee4))

## [0.6.11](https://github.com/grafana/crocochrome/compare/v0.6.10...v0.6.11) (2025-10-03)


### Miscellaneous Chores

* Update docker/login-action digest to 5e57cd1 ([#298](https://github.com/grafana/crocochrome/issues/298)) ([376ac7f](https://github.com/grafana/crocochrome/commit/376ac7f3a6c4e0d739d676a6af1ec4a2a6d1d3f5))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v140.0.7339.207-r0-3.22.1 ([#299](https://github.com/grafana/crocochrome/issues/299)) ([e37239c](https://github.com/grafana/crocochrome/commit/e37239cc0ab4fe00d98d16a5ff7a6c53de24f503))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:140.0.7339.185-r0-3.22.1 Docker digest to 130fb63 ([b4cbe99](https://github.com/grafana/crocochrome/commit/b4cbe9958a801bd0bafcd0716a1c81572799fc0a))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.21.0 ([#297](https://github.com/grafana/crocochrome/issues/297)) ([5554346](https://github.com/grafana/crocochrome/commit/555434668119bd13aa9fdfb67f63c696a44fb81b))
* Update grafana/k6 Docker tag to v1.3.0 ([#296](https://github.com/grafana/crocochrome/issues/296)) ([a147e3d](https://github.com/grafana/crocochrome/commit/a147e3dbcbad2baf16504d32c4950a17391e72af))
* Update grafana/sm-renovate digest to d34ecb4 ([#295](https://github.com/grafana/crocochrome/issues/295)) ([4ef6193](https://github.com/grafana/crocochrome/commit/4ef6193e58a63d1257c29864a5274c201a0056a6))
* Update grafana/sm-renovate digest to e468a07 ([#292](https://github.com/grafana/crocochrome/issues/292)) ([70ff831](https://github.com/grafana/crocochrome/commit/70ff83105ec526e9c25e1e419f60ae600e276830))

## [0.6.10](https://github.com/grafana/crocochrome/compare/v0.6.9...v0.6.10) (2025-09-23)


### Miscellaneous Chores

* Update actions/create-github-app-token digest to 6701853 ([#285](https://github.com/grafana/crocochrome/issues/285)) ([62f60b9](https://github.com/grafana/crocochrome/commit/62f60b962f51981f3b0a0909d52b4f10451e58f5))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v140 ([#291](https://github.com/grafana/crocochrome/issues/291)) ([8415833](https://github.com/grafana/crocochrome/commit/84158330f301d583231389a59b7eafe29df45f4b))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:139.0.7258.154-r0-3.22.1 Docker digest to 8a396e1 ([#288](https://github.com/grafana/crocochrome/issues/288)) ([64daa86](https://github.com/grafana/crocochrome/commit/64daa865a05d1e5982a38454c68ed359591d5a85))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.20.0 ([#289](https://github.com/grafana/crocochrome/issues/289)) ([b15ca00](https://github.com/grafana/crocochrome/commit/b15ca00bc76e885dfb0fbf6ae5b8892eba90eba4))
* Update grafana/sm-renovate digest to 570e10e ([#286](https://github.com/grafana/crocochrome/issues/286)) ([4e56cdf](https://github.com/grafana/crocochrome/commit/4e56cdf78498a7de49662510f903e31dc49191ca))
* Update module github.com/testcontainers/testcontainers-go to v0.39.0 ([#290](https://github.com/grafana/crocochrome/issues/290)) ([c7fa35f](https://github.com/grafana/crocochrome/commit/c7fa35fe62d99f6a62428c4e20288553f4dc1c5d))

## [0.6.9](https://github.com/grafana/crocochrome/compare/v0.6.8...v0.6.9) (2025-09-11)


### Miscellaneous Chores

* Update actions/setup-go action to v6 ([8e09b44](https://github.com/grafana/crocochrome/commit/8e09b44564dbfaa5bfa9b419e6893effcc676c2c))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:139.0.7258.154-r0-3.22.1 Docker digest to 59612ba ([#283](https://github.com/grafana/crocochrome/issues/283)) ([c45b4b3](https://github.com/grafana/crocochrome/commit/c45b4b35127485dabcc78150863d155d7e723335))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:139.0.7258.154-r0-3.22.1 Docker digest to 6b2ac21 ([fce1dd0](https://github.com/grafana/crocochrome/commit/fce1dd0cb1782d3b0b56a3431970ba06f08e4d02))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1 ([9a50d15](https://github.com/grafana/crocochrome/commit/9a50d15993157b39a4b013b6f5432526dddca1e9))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.19.0 ([#284](https://github.com/grafana/crocochrome/issues/284)) ([79a35ea](https://github.com/grafana/crocochrome/commit/79a35ea9c82b5ae785df389091f53acc88bfdac1))
* Update grafana/sm-renovate digest to b61cb8e ([a6369a5](https://github.com/grafana/crocochrome/commit/a6369a5b97d5888bba29c465f0864b2618ba7ed3))
* Update module github.com/prometheus/client_golang to v1.23.2 ([ff914e2](https://github.com/grafana/crocochrome/commit/ff914e2c23bc9a61df40bd7b3158b45647557b17))

## [0.6.8](https://github.com/grafana/crocochrome/compare/v0.6.7...v0.6.8) (2025-09-05)


### Fixes

* renovate-approve: use target platform-managed renovate ([3f89964](https://github.com/grafana/crocochrome/commit/3f8996433c55040ac8edfa58d58896f3f6d688d3))


### Miscellaneous Chores

* add renovate-approve workflow ([fe2b635](https://github.com/grafana/crocochrome/commit/fe2b635c6a699231429ac36cb58358e5c042313f))
* renovate-approve: pin digest ([386c15b](https://github.com/grafana/crocochrome/commit/386c15ba066a8ef9ece275e368114be58bd4d8ac))
* renovate: include grafana-build-tools preset ([#275](https://github.com/grafana/crocochrome/issues/275)) ([ba39cd8](https://github.com/grafana/crocochrome/commit/ba39cd8129ae4fca7276f735429c22f3dd0dfddc))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.18.1 ([#271](https://github.com/grafana/crocochrome/issues/271)) ([e68cb8c](https://github.com/grafana/crocochrome/commit/e68cb8c19eaed8aa72ff538f5688c6cb2cc58a63))
* Update module github.com/prometheus/client_golang to v1.23.1 ([#276](https://github.com/grafana/crocochrome/issues/276)) ([1ba646a](https://github.com/grafana/crocochrome/commit/1ba646a691f4ac6236c065f5b65ca2caf53923fa))

## [0.6.7](https://github.com/grafana/crocochrome/compare/v0.6.6...v0.6.7) (2025-08-30)


### Miscellaneous Chores

* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v139.0.7258.154-r0-3.22.1 ([#267](https://github.com/grafana/crocochrome/issues/267)) ([016593f](https://github.com/grafana/crocochrome/commit/016593f0658a937dcd959e80343ef735ed8d51ed))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.17.0 ([#269](https://github.com/grafana/crocochrome/issues/269)) ([10cc8a5](https://github.com/grafana/crocochrome/commit/10cc8a5168398064f651723e97cd85b0a009f272))

## [0.6.6](https://github.com/grafana/crocochrome/compare/v0.6.5...v0.6.6) (2025-08-27)


### Miscellaneous Chores

* renovate: pivot to platform-managed renovate ([6e5dd1e](https://github.com/grafana/crocochrome/commit/6e5dd1e81f1a98d177892a5cbc31c415251a9c20))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:139.0.7258.66-r0-3.22.1 Docker digest to 3e6e533 ([72b2bd3](https://github.com/grafana/crocochrome/commit/72b2bd35b542abaf5b44012d524c459fcd281526))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.14.0 ([#256](https://github.com/grafana/crocochrome/issues/256)) ([69f37f5](https://github.com/grafana/crocochrome/commit/69f37f580306c542d49a9b7ed246ef1e1e5c783f))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.15.0 ([#263](https://github.com/grafana/crocochrome/issues/263)) ([927ffa8](https://github.com/grafana/crocochrome/commit/927ffa8099701ff74473dabc8d3fdc55dbf72d18))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.16.0 ([#264](https://github.com/grafana/crocochrome/issues/264)) ([7399389](https://github.com/grafana/crocochrome/commit/7399389afe994e6a542cfcbdf7eae1cc4679547a))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.16.1 ([#265](https://github.com/grafana/crocochrome/issues/265)) ([28d09ea](https://github.com/grafana/crocochrome/commit/28d09ea204ad4f3a9df179863f768c2705ee8444))
* Update googleapis/release-please-action digest to c2a5a2b ([#262](https://github.com/grafana/crocochrome/issues/262)) ([fd859a5](https://github.com/grafana/crocochrome/commit/fd859a5ac93a5cffa1d630d3f711f7809ef3bdc4))
* Update grafana/k6 Docker tag to v1.2.2 ([#258](https://github.com/grafana/crocochrome/issues/258)) ([ffaca5b](https://github.com/grafana/crocochrome/commit/ffaca5be3c2ddd7fbc27fa5d379a62cd63b05b6f))
* Update grafana/k6 Docker tag to v1.2.3 ([#266](https://github.com/grafana/crocochrome/issues/266)) ([ce79313](https://github.com/grafana/crocochrome/commit/ce793132000adabfbf5bc339651bb3eccdd197b6))
* Update module github.com/docker/docker to v28.3.3+incompatible [SECURITY] ([#260](https://github.com/grafana/crocochrome/issues/260)) ([3250806](https://github.com/grafana/crocochrome/commit/3250806eda0e5908fd6e7221c918f02f2b58fa17))

## [0.6.5](https://github.com/grafana/crocochrome/compare/v0.6.4...v0.6.5) (2025-08-15)


### Miscellaneous Chores

* Update actions/checkout action to v4.3.0 ([#250](https://github.com/grafana/crocochrome/issues/250)) ([24d3c61](https://github.com/grafana/crocochrome/commit/24d3c61c538e565bc252fa7cd9016c8a0e1916c4))
* Update actions/checkout action to v5 ([#251](https://github.com/grafana/crocochrome/issues/251)) ([1057e49](https://github.com/grafana/crocochrome/commit/1057e49aa17e485a2814dccdb226fdf8e5d9c302))
* Update actions/checkout digest to 08eba0b ([#249](https://github.com/grafana/crocochrome/issues/249)) ([2cc19cc](https://github.com/grafana/crocochrome/commit/2cc19ccecfa1dd498d8f6aa7a848c0e660565449))
* Update actions/create-github-app-token digest to a8d6161 ([#248](https://github.com/grafana/crocochrome/issues/248)) ([e9628b4](https://github.com/grafana/crocochrome/commit/e9628b4a91f7b981336d4f8b111f917ea600accb))
* Update docker/login-action digest to 184bdaa ([#243](https://github.com/grafana/crocochrome/issues/243)) ([494e41b](https://github.com/grafana/crocochrome/commit/494e41bd5ae1c94b006352c400d367ac18a828b5))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v139 ([#252](https://github.com/grafana/crocochrome/issues/252)) ([222476b](https://github.com/grafana/crocochrome/commit/222476b47edaf72c853a7f3cc980aaf85bd51e52))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:138.0.7204.157-r0-3.22.1 Docker digest to 340d57b ([#245](https://github.com/grafana/crocochrome/issues/245)) ([a0d515c](https://github.com/grafana/crocochrome/commit/a0d515ca8b4658c62c3ef0de912b136b02835191))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.12.0 ([#242](https://github.com/grafana/crocochrome/issues/242)) ([9d92be8](https://github.com/grafana/crocochrome/commit/9d92be8d8cfab930a52f180ad6108a250b0eb076))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.12.1 ([#247](https://github.com/grafana/crocochrome/issues/247)) ([1364fe6](https://github.com/grafana/crocochrome/commit/1364fe69036f112e9b8babc82d8a1bd0e689eaa3))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.13.0 ([#254](https://github.com/grafana/crocochrome/issues/254)) ([6d5b131](https://github.com/grafana/crocochrome/commit/6d5b131255cb5a163d30f2db0438156d1b1484a3))
* Update grafana/k6 Docker tag to v1.2.1 ([#253](https://github.com/grafana/crocochrome/issues/253)) ([4258c67](https://github.com/grafana/crocochrome/commit/4258c6783949de091545d5f142623d1a6ef0858f))

## [0.6.4](https://github.com/grafana/crocochrome/compare/v0.6.3...v0.6.4) (2025-08-01)


### Miscellaneous Chores

* Update module github.com/prometheus/client_golang to v1.23.0 ([#240](https://github.com/grafana/crocochrome/issues/240)) ([e4925a0](https://github.com/grafana/crocochrome/commit/e4925a0a3815baee02db16aafc29f05420d00fc6))

## [0.6.3](https://github.com/grafana/crocochrome/compare/v0.6.2...v0.6.3) (2025-07-22)


### Miscellaneous Chores

* doc: document more sandbox experiments, add summary table ([#229](https://github.com/grafana/crocochrome/issues/229)) ([75519e8](https://github.com/grafana/crocochrome/commit/75519e8fa9f933498cc1593c570cc1ec2f6ab795))
* renovate: replace fileMatch with managerFilePatterns ([7d7c91d](https://github.com/grafana/crocochrome/commit/7d7c91deb972dcb7907cdea0de598a9322da81c3))
* Update dependency go to v1.24.5 ([dadfe76](https://github.com/grafana/crocochrome/commit/dadfe7645b8c3c39ab5dae819327fead2ef36c88))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v138.0.7204.157-r0-3.22.1 ([9b3572e](https://github.com/grafana/crocochrome/commit/9b3572ecaa10cb0556c616c6c20f7d8fbedeb082))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v138.0.7204.93-r0-3.22.1 ([#238](https://github.com/grafana/crocochrome/issues/238)) ([eec1f3d](https://github.com/grafana/crocochrome/commit/eec1f3d0f56f70acaa85a3a086d4491856f39b95))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:138.0.7204.93-r0-3.22.0 Docker digest to 342d53b ([#235](https://github.com/grafana/crocochrome/issues/235)) ([338cd76](https://github.com/grafana/crocochrome/commit/338cd7608aa2d0c8557d7957869633a4598fb8ae))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.10.0 ([#236](https://github.com/grafana/crocochrome/issues/236)) ([5388904](https://github.com/grafana/crocochrome/commit/53889046a40540c19b105b824ffd38868737b215))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.9.0 ([#233](https://github.com/grafana/crocochrome/issues/233)) ([da79aa0](https://github.com/grafana/crocochrome/commit/da79aa00ab122e0c997dd186e12d1facde533e3c))
* Update module github.com/testcontainers/testcontainers-go to v0.38.0 ([#237](https://github.com/grafana/crocochrome/issues/237)) ([15593be](https://github.com/grafana/crocochrome/commit/15593be38bccc6ed4cbd44ec9f017b46696cab38))

## [0.6.2](https://github.com/grafana/crocochrome/compare/v0.6.1...v0.6.2) (2025-07-07)


### Miscellaneous Chores

* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.8.0 ([#225](https://github.com/grafana/crocochrome/issues/225)) ([d677df4](https://github.com/grafana/crocochrome/commit/d677df4ae80921c9ea2804d60071169bc03c8d4c))

## [0.6.1](https://github.com/grafana/crocochrome/compare/v0.6.0...v0.6.1) (2025-07-01)


### Miscellaneous Chores

* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v138.0.7204.93-r0-3.22.0 ([3cd7c91](https://github.com/grafana/crocochrome/commit/3cd7c91e2cae3ecae020c23b0280788b1f767582))

## [0.6.0](https://github.com/grafana/crocochrome/compare/v0.5.11...v0.6.0) (2025-06-30)


### Features

* ci: run test suite on arm ([d3a9c62](https://github.com/grafana/crocochrome/commit/d3a9c628334b082915b2e931526378127c8ef12f))


### Miscellaneous Chores

* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v138 ([7719263](https://github.com/grafana/crocochrome/commit/77192634cf6e82b7a48aa51037514e3dbf2eea06))
* Update grafana/k6 Docker tag to v1.1.0 ([f682898](https://github.com/grafana/crocochrome/commit/f68289836531f488ed1be9f867a67e699b1acde9))

## [0.5.11](https://github.com/grafana/crocochrome/compare/v0.5.10...v0.5.11) (2025-06-20)


### Miscellaneous Chores

* Update docker/setup-buildx-action digest to e468171 ([4f9e72a](https://github.com/grafana/crocochrome/commit/4f9e72aa47b7f409d74ef572bc8335a29caab76c))

## [0.5.10](https://github.com/grafana/crocochrome/compare/v0.5.9...v0.5.10) (2025-06-19)


### Miscellaneous Chores

* Dockerfile: update chromium-swiftshader-alpine to 137.0.7151.103-r0-edge ([82ff076](https://github.com/grafana/crocochrome/commit/82ff07608807b6b23a25e517cbe73d9d5a80bbad))

## [0.5.9](https://github.com/grafana/crocochrome/compare/v0.5.8...v0.5.9) (2025-06-19)


### Miscellaneous Chores

* Update docker/setup-buildx-action digest to 18ce135 ([54a514a](https://github.com/grafana/crocochrome/commit/54a514ad638468ee041b075d79ec932a9f97f0f4))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:137.0.7151.68-r0-3.22.0 Docker digest to 5f6a1fc ([378128a](https://github.com/grafana/crocochrome/commit/378128a176d4a7b1ebd1a49bbd7a21b73964add6))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:137.0.7151.68-r0-3.22.0 Docker digest to d1b6268 ([a9618a3](https://github.com/grafana/crocochrome/commit/a9618a357d4b4b5a386ddf2abeb308c635c153fd))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.7.3 ([ddc1207](https://github.com/grafana/crocochrome/commit/ddc1207c7039740f1b37169a5de4ebdd525f3219))

## [0.5.8](https://github.com/grafana/crocochrome/compare/v0.5.7...v0.5.8) (2025-06-10)


### Fixes

* rename chomium-sandbox.md to chromium-sandbox.md ([#203](https://github.com/grafana/crocochrome/issues/203)) ([338faa1](https://github.com/grafana/crocochrome/commit/338faa1e9aacb4e664b273e2c31d217babbf9eab))


### Miscellaneous Chores

* ci: do not use buildx cache for releases ([e66002d](https://github.com/grafana/crocochrome/commit/e66002dae2df2a9e94bcb5c97290cd96b6bcca33))
* Update actions/create-github-app-token digest to df432ce ([#189](https://github.com/grafana/crocochrome/issues/189)) ([9982aee](https://github.com/grafana/crocochrome/commit/9982aee7d74cef66a18fdbcfbf9d39c7484bfa97))
* Update actions/setup-go digest to d35c59a ([#196](https://github.com/grafana/crocochrome/issues/196)) ([44bcc14](https://github.com/grafana/crocochrome/commit/44bcc1451691ecf9dc3655584930ae6a5c13c42f))
* Update dependency go to v1.24.4 ([d96972a](https://github.com/grafana/crocochrome/commit/d96972a9afd45cf11554a0ee75530e191682944b))
* Update docker/build-push-action digest to 1dc7386 ([#198](https://github.com/grafana/crocochrome/issues/198)) ([283943c](https://github.com/grafana/crocochrome/commit/283943cf0dcb6292cc969ecf853c5d90c5e44468))
* Update docker/build-push-action digest to 2634353 ([2e18143](https://github.com/grafana/crocochrome/commit/2e18143039847a576374e7e99f67a6e4c42d37b2))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v135.0.7049.95-r0-3.21.3 ([#191](https://github.com/grafana/crocochrome/issues/191)) ([217601b](https://github.com/grafana/crocochrome/commit/217601bcaaf9ff5688e7a0aa7f26982f626cc65b))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v136 ([bbf0227](https://github.com/grafana/crocochrome/commit/bbf0227456ba9bd75f193afc979d5fc3d7b19c18))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v137 ([a71712a](https://github.com/grafana/crocochrome/commit/a71712a7c92c3e4f7e26983c1ad773a56e16fa8a))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.5.2 ([#199](https://github.com/grafana/crocochrome/issues/199)) ([dab2d42](https://github.com/grafana/crocochrome/commit/dab2d429b5583d56a018cb1559a00785970612ab))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.6.0 ([#200](https://github.com/grafana/crocochrome/issues/200)) ([d14f01f](https://github.com/grafana/crocochrome/commit/d14f01f3911bcaa94a1f2f6dcbdb6b4b40c5d6c4))
* Update golangci/golangci-lint-action digest to 55c2c14 ([c90ff18](https://github.com/grafana/crocochrome/commit/c90ff18511220c3868dc90a3a52c1be5c17ab124))
* Update grafana/k6 Docker tag to v0.59.0 ([#192](https://github.com/grafana/crocochrome/issues/192)) ([0e40b58](https://github.com/grafana/crocochrome/commit/0e40b58e47e4cf4732e2b2ccc1a9ff2956072db8))
* Update grafana/k6 Docker tag to v1 ([ad74615](https://github.com/grafana/crocochrome/commit/ad74615fa4ca27d5b7bd82a21fede4d8b1c2870f))

## [0.5.7](https://github.com/grafana/crocochrome/compare/v0.5.6...v0.5.7) (2025-05-06)


### Miscellaneous Chores

* Update docker/build-push-action digest to 14487ce ([0f23799](https://github.com/grafana/crocochrome/commit/0f23799eef48c6de01a2274d019741b09d01e67d))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.4.0 ([#188](https://github.com/grafana/crocochrome/issues/188)) ([60fc293](https://github.com/grafana/crocochrome/commit/60fc293bafb37703ad79e62d74e3617399e62be3))

## [0.5.6](https://github.com/grafana/crocochrome/compare/v0.5.5...v0.5.6) (2025-04-25)


### Miscellaneous Chores

* Update module github.com/testcontainers/testcontainers-go to v0.37.0 ([#185](https://github.com/grafana/crocochrome/issues/185)) ([1f2132b](https://github.com/grafana/crocochrome/commit/1f2132b2b3f4f97fb22ac083995139cd3bc99dad))

## [0.5.5](https://github.com/grafana/crocochrome/compare/v0.5.4...v0.5.5) (2025-04-16)


### Miscellaneous Chores

* Update actions/setup-go digest to 0aaccfd ([0e861ef](https://github.com/grafana/crocochrome/commit/0e861ef99167fb7e8b521eadaf292f66f66f92af))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v135 ([9fc5632](https://github.com/grafana/crocochrome/commit/9fc563261ea62cf0074f59e942aae44cda5e5dd2))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.2.0 ([0d28723](https://github.com/grafana/crocochrome/commit/0d2872318bbf24bb02e02e046b6571ff317e9407))
* Update module github.com/prometheus/client_golang to v1.22.0 ([b18e20e](https://github.com/grafana/crocochrome/commit/b18e20efa648806adc214ea2182ba0a7abaeb509))

## [0.5.4](https://github.com/grafana/crocochrome/compare/v0.5.3...v0.5.4) (2025-04-04)


### Miscellaneous Chores

* Update actions/create-github-app-token action to v2 ([6c0104d](https://github.com/grafana/crocochrome/commit/6c0104da8682af7092a27fbad61763c5938fc38b))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v134 ([406ace0](https://github.com/grafana/crocochrome/commit/406ace00d6086f27b63652e97bbdc7a72f058a10))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1.1.0 ([d578400](https://github.com/grafana/crocochrome/commit/d57840022b7159325524ba423b3e54145122d175))
* Update grafana/k6 Docker tag to v0.58.0 ([f498599](https://github.com/grafana/crocochrome/commit/f498599997ed30ba47ba050360e3853b57073f56))
* Update module github.com/testcontainers/testcontainers-go to v0.36.0 ([d418aa5](https://github.com/grafana/crocochrome/commit/d418aa58b5e740be604a521d455bf274795bf0c1))

## [0.5.3](https://github.com/grafana/crocochrome/compare/v0.5.2...v0.5.3) (2025-03-21)


### Miscellaneous Chores

* Update ghcr.io/grafana/grafana-build-tools Docker tag to v1 ([#168](https://github.com/grafana/crocochrome/issues/168)) ([0df2bcf](https://github.com/grafana/crocochrome/commit/0df2bcf893284a2f7d59d57ae5b542fb6da0fdb0))

## [0.5.2](https://github.com/grafana/crocochrome/compare/v0.5.1...v0.5.2) (2025-03-19)


### Miscellaneous Chores

* Update docker/login-action digest to 74a5d14 ([cf37736](https://github.com/grafana/crocochrome/commit/cf37736d248f59cf9ac44c155c2ebca19104c426))
* Update golangci/golangci-lint-action digest to 4696ba8 ([#162](https://github.com/grafana/crocochrome/issues/162)) ([1309038](https://github.com/grafana/crocochrome/commit/13090386747fe01f731f77b8a5925f3911268214))

## [0.5.1](https://github.com/grafana/crocochrome/compare/v0.5.0...v0.5.1) (2025-03-08)


### Miscellaneous Chores

* remove unused renovate-app.json ([3f5dcfa](https://github.com/grafana/crocochrome/commit/3f5dcfa4ac8725be0e54e61144f84f1f8012b51a))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v133.0.6943.141-r0-3.21.3 ([6b89a8c](https://github.com/grafana/crocochrome/commit/6b89a8c38bff91967a127fc5b59fb8103717e1f4))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v0.40.3 ([33d6d04](https://github.com/grafana/crocochrome/commit/33d6d0446a1a8bce3664b221e8b60095edbdc0da))
* Update googleapis/release-please-action digest to 26ac09b ([#159](https://github.com/grafana/crocochrome/issues/159)) ([307c59d](https://github.com/grafana/crocochrome/commit/307c59db8a4c58795705cc4aa9978ba51f472f25))
* Update googleapis/release-please-action digest to a02a34c ([da8a513](https://github.com/grafana/crocochrome/commit/da8a513f353281203d6bb599dbd5c5fe00661038))
* Update module github.com/prometheus/client_golang to v1.21.1 ([3ad70a2](https://github.com/grafana/crocochrome/commit/3ad70a29203d43596cbe167b1e8aa05e95c6439a))

## [0.5.0](https://github.com/grafana/crocochrome/compare/v0.4.2...v0.5.0) (2025-03-04)


### Features

* add policy bot configuration ([#112](https://github.com/grafana/crocochrome/issues/112)) ([a45d434](https://github.com/grafana/crocochrome/commit/a45d434c5a18db176666a3e69458dc0c787179ee))
* Add release-please ([#113](https://github.com/grafana/crocochrome/issues/113)) ([160439f](https://github.com/grafana/crocochrome/commit/160439f79be70aa7370374a13597f9fe3751795f))


### Fixes

* Fix release-please manifest file ([#115](https://github.com/grafana/crocochrome/issues/115)) ([f0616a6](https://github.com/grafana/crocochrome/commit/f0616a694547587bf0525fa9a994773803d7bfbf))


### Miscellaneous Chores

* add integration tests ([#45](https://github.com/grafana/crocochrome/issues/45)) ([53cef04](https://github.com/grafana/crocochrome/commit/53cef04ac200ca4ce2797baa2a6ba2360c0cb4cd))
* remove integration test memory limit, make docker dep indirect ([c00981e](https://github.com/grafana/crocochrome/commit/c00981e03d33a2efcbb9eef19fd9d7d8e49af2c4))
* renovate: use prefix from preset ([b2af0a0](https://github.com/grafana/crocochrome/commit/b2af0a03dcde059b2db88074d7c94a5b1be6cec3))
* Update actions/create-github-app-token digest to 0d56448 ([1c9c45d](https://github.com/grafana/crocochrome/commit/1c9c45daf208acd76834535f12d7b8e5c5d7df68))
* Update actions/create-github-app-token digest to 21cfef2 ([e7efb66](https://github.com/grafana/crocochrome/commit/e7efb66ae860d25478d525ab9bc983c2a44acc9c))
* update CODEOWNERS ([707a046](https://github.com/grafana/crocochrome/commit/707a046f9212da0346f43a38d4a3d6e592457bca))
* Update docker/build-push-action digest to 0adf995 ([b352f3c](https://github.com/grafana/crocochrome/commit/b352f3c25ce2033756c347885e018f8918dbf927))
* Update docker/build-push-action digest to 471d1dc ([fe474bc](https://github.com/grafana/crocochrome/commit/fe474bc7e2e75d9867b5039a09a114eb7197db99))
* Update docker/setup-buildx-action digest to b5ca514 ([074eb1c](https://github.com/grafana/crocochrome/commit/074eb1cb5d98df7ebea53f035a9cfa09cc8fad97))
* Update docker/setup-buildx-action digest to f7ce87c ([11db6d1](https://github.com/grafana/crocochrome/commit/11db6d1c5d7845bfb093270ec6d015a39ab72fd8))
* Update docker/setup-qemu-action digest to 2910929 ([36b7a83](https://github.com/grafana/crocochrome/commit/36b7a834bcb497e8552d78d1bdfe5a00e0ae9e96))
* Update docker/setup-qemu-action digest to 4574d27 ([3a3b3f4](https://github.com/grafana/crocochrome/commit/3a3b3f4e3b6869d7a47d337441f7aff58e711ff9))
* Update docker/setup-qemu-action digest to 5964de0 ([#150](https://github.com/grafana/crocochrome/issues/150)) ([53492f5](https://github.com/grafana/crocochrome/commit/53492f5d9c81264a1f29d53dfed8b1e731f011d7))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v132.0.6834.83-r0-3.21.3 ([df0cb3d](https://github.com/grafana/crocochrome/commit/df0cb3df39cee2b8c30ec246f64c4d0b6c36690c))
* Update ghcr.io/grafana/chromium-swiftshader-alpine Docker tag to v133 ([292067b](https://github.com/grafana/crocochrome/commit/292067b58b2f5ccbb4544005f805854cac1b5670))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:132.0.6834.83-r0-3.21.2 Docker digest to a9a4c45 ([6f5fd5d](https://github.com/grafana/crocochrome/commit/6f5fd5d111362d1948bc99ecc4af7f7749e8ca53))
* Update ghcr.io/grafana/chromium-swiftshader-alpine:133.0.6943.126-r0-3.21.3 Docker digest to 7cc56b2 ([fa94e35](https://github.com/grafana/crocochrome/commit/fa94e3541e7b87626587dc50e173ce272271b893))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v0.38.0 ([#132](https://github.com/grafana/crocochrome/issues/132)) ([c83565e](https://github.com/grafana/crocochrome/commit/c83565e939a08c725d943c7e815cefc7dc401614))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v0.38.1 ([#134](https://github.com/grafana/crocochrome/issues/134)) ([b0f911d](https://github.com/grafana/crocochrome/commit/b0f911df7e14103c57ba54f36555c2302c5bcac1))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v0.39.0 ([55f1299](https://github.com/grafana/crocochrome/commit/55f129900fb9b1f74698db92741b8a841a7f3d60))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v0.39.1 ([#138](https://github.com/grafana/crocochrome/issues/138)) ([d3d6ece](https://github.com/grafana/crocochrome/commit/d3d6eced7e12e2cc8e65c985a2bcffc8b484320f))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v0.40.0 ([21fcdad](https://github.com/grafana/crocochrome/commit/21fcdadfa8a1cab4123c34425e69b41ae98646c9))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v0.40.1 ([f3a3755](https://github.com/grafana/crocochrome/commit/f3a3755f6c963de4d7bfb4bfae75df2528f06eca))
* Update ghcr.io/grafana/grafana-build-tools Docker tag to v0.40.2 ([c8e6b01](https://github.com/grafana/crocochrome/commit/c8e6b0126d57310d7cba7b2d8648d116e8d7b626))
* Update golangci/golangci-lint-action digest to 051d919 ([00eb03f](https://github.com/grafana/crocochrome/commit/00eb03fd63308aaec7a3344294e55dc06252a5d4))
* Update golangci/golangci-lint-action digest to 2226d7c ([9aa6ed1](https://github.com/grafana/crocochrome/commit/9aa6ed1b48963092f835f21f18cc0cbbca155d94))
* Update grafana/k6 Docker tag to v0.57.0 ([e3ec4d0](https://github.com/grafana/crocochrome/commit/e3ec4d0786f8a0beeedebd3d73b191cb6363e7b3))
* Update module github.com/prometheus/client_golang to v1.21.0 ([#143](https://github.com/grafana/crocochrome/issues/143)) ([9472ab6](https://github.com/grafana/crocochrome/commit/9472ab6e674aaab21bfdde8a2d1c45467a59c3ab))
