# Changelog

## [2.1.6](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v2.1.5...@kcconfigs/tsconfig+v2.1.6) (2026-12-21)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.6.5 to 2.6.7 ([#308](https://github.com/kc-workspace/kcws/issues/308)) ([d87c60f](https://github.com/kc-workspace/kcws/commit/d87c60fff9bbdc54d9ba5fa3090c96dd3f4ce567))
* **deps-dev:** bump @biomejs/biome from 2.6.7 to 2.6.11 ([035863f](https://github.com/kc-workspace/kcws/commit/035863fe70598440cb971c0379d8798fc7d6594e))
* **deps:** batch dependency upgrades and audit fixes ([5846ddd](https://github.com/kc-workspace/kcws/commit/5846ddddb73f63e88e8c499e5dd2999af5071367))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kctypes/generic bumped to 3.1.1
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.3
  * peerDependencies
    * @kctypes/generic bumped to 3.1.1

## [2.1.5](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v2.1.4...@kcconfigs/tsconfig+v2.1.5) (2026-11-06)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.2

## [2.1.4](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v2.1.3...@kcconfigs/tsconfig+v2.1.4) (2026-11-05)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.1

## [2.1.3](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v3.0.1...@kcconfigs/tsconfig+v2.1.3) (2026-11-05)


### ⚠ BREAKING CHANGES

* **kcconfigs/biome:** requires Biome 2.6.0 or newer. Extend presets as @kcconfigs/biome/configs/<name> instead of @kcconfigs/biome or @kcconfigs/biome/<name>.
* **kcconfigs/tsconfig:** Require Node.js 22 or newer.

### Features

* **kcconfigs/biome:** publish presets through a Biome manifest ([56d882b](https://github.com/kc-workspace/kcws/commit/56d882bc43e081ec9dc8c4b341ae870d16337765))
* **kcconfigs/tsconfig:** add bun feature and preset configs ([ccbf7f3](https://github.com/kc-workspace/kcws/commit/ccbf7f3d56cbc1f03dc37d69841d321796aec7b2))
* **kcconfigs/tsconfig:** include all typescript files from root in bun preset ([#259](https://github.com/kc-workspace/kcws/issues/259)) ([c1aca40](https://github.com/kc-workspace/kcws/commit/c1aca400b7286527d67cae5d9adb8f9523240fc0))


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.15 to 2.6.2 ([169a69d](https://github.com/kc-workspace/kcws/commit/169a69df4a9259db4bb83b9b15c3d02d57f987ad))
* **deps-dev:** bump @biomejs/biome from 2.5.6 to 2.5.7 ([#205](https://github.com/kc-workspace/kcws/issues/205)) ([025fbd5](https://github.com/kc-workspace/kcws/commit/025fbd552f6166290dabbbc9a30fb91b5c819ffa))
* **deps-dev:** bump @biomejs/biome from 2.5.7 to 2.5.11 ([#227](https://github.com/kc-workspace/kcws/issues/227)) ([25dcfae](https://github.com/kc-workspace/kcws/commit/25dcfae79543746f01a39a2d8463643d2d662926))
* **deps-dev:** bump biome, vitest, tsdown and dev tooling ([b396c8c](https://github.com/kc-workspace/kcws/commit/b396c8c4d500142b6ee41d8d993f7a6aa9a0bdda))
* **deps:** bump @biomejs/biome from 2.4.15 to 2.5.3 ([#171](https://github.com/kc-workspace/kcws/issues/171)) ([97638f0](https://github.com/kc-workspace/kcws/commit/97638f01c158a1a55c620edf1126480e314e783d))
* **deps:** bump @types/bun from 1.3.14 to 1.4.0 ([#224](https://github.com/kc-workspace/kcws/issues/224)) ([ad74e83](https://github.com/kc-workspace/kcws/commit/ad74e8363b5c2f3c19dcb03bf07e623a27fdc294))
* **deps:** bump @types/bun from 1.4.2 to 1.4.3 ([#274](https://github.com/kc-workspace/kcws/issues/274)) ([e33537a](https://github.com/kc-workspace/kcws/commit/e33537a54e04099ce4b4c51a3ff6e2e2c3ccaf32))
* **deps:** bump @types/node from 24.13.3 to 24.19.0 ([#256](https://github.com/kc-workspace/kcws/issues/256)) ([c662bad](https://github.com/kc-workspace/kcws/commit/c662badf8e98b0a6828777959a965668e19f2c44))
* **deps:** bump @types/node from 24.19.0 to 24.19.2 ([#268](https://github.com/kc-workspace/kcws/issues/268)) ([2f1b372](https://github.com/kc-workspace/kcws/commit/2f1b372b7ab3e8d3778cb01624c8edaf86777e81))
* **deps:** upgrade biome from 2.5.3 to 2.5.6 ([dc5e4ef](https://github.com/kc-workspace/kcws/commit/dc5e4efb2a521538f7bb27be922390a4ed67d53c))
* **kcconfigs/tsconfig:** add lit support (https://lit.dev/) ([0cb7b74](https://github.com/kc-workspace/kcws/commit/0cb7b7407c3501ae0f3c4c11b7d7bf280d330569))
* **kcconfigs/tsconfig:** no reason to ignore example, config, and test file on tsconfig ([1fdf964](https://github.com/kc-workspace/kcws/commit/1fdf9648727afdb5ff08531fa0db4914ebfcd1f6))


### Bugfixes

* **kcconfigs/tsconfig:** @types/* and [@kctypes](https://github.com/kctypes) is optional peer when use with pnpm ([b335c38](https://github.com/kc-workspace/kcws/commit/b335c3880f2566d5bfb8afa3f4dbb4e29fec2a39))


### Documentation

* **kcconfigs/tsconfig:** add jscpd ignore markers to reduce false positives ([2b11147](https://github.com/kc-workspace/kcws/commit/2b111477af65a80c3ac882b23b12d35a02f0122f))
* **kcconfigs/tsconfig:** add React section to table of contents ([87a7335](https://github.com/kc-workspace/kcws/commit/87a73358aa58227b99b9bc6107333c806e87ce4d))
* **kcconfigs/tsconfig:** refresh docs ([42f497a](https://github.com/kc-workspace/kcws/commit/42f497aab25118e537d3ec62f8ad8622da6fab1a))
* **kcconfigs/tsconfig:** remove old todo annotation from readme ([b80b515](https://github.com/kc-workspace/kcws/commit/b80b5150cde1c7fd8a6dbc6d2cb957d627e0c7b4))
* **kcconfigs/tsconfig:** remove stale envs/node from example ([df26baf](https://github.com/kc-workspace/kcws/commit/df26baf6bdb061b1df7f59b2428cb486c2988ba0))


### Code Refactoring

* change scripts from `:check` to `check:*` ([e904cd2](https://github.com/kc-workspace/kcws/commit/e904cd268f9935c784a9693b1ec12dd60f5e5fa3))


### Miscellaneous Chores

* **kcconfigs/tsconfig:** force update v3.0.0 =&gt; v3.0.1 ([58a5d18](https://github.com/kc-workspace/kcws/commit/58a5d1882e54a6424cb254f87843ad8f0453adbb))
* **kcconfigs/tsconfig:** force update v3.0.1 =&gt; v2.1.3 ([1398830](https://github.com/kc-workspace/kcws/commit/1398830664897a9e4004559ebd678a047b0812ab))
* **kcconfigs/tsconfig:** require Node 22 ([b6b771c](https://github.com/kc-workspace/kcws/commit/b6b771c14599fbec5552473b9120151b759d5eb0))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kctypes/generic bumped to 3.1.0
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.0
  * peerDependencies
    * @kctypes/generic bumped to 3.1.0

## [2.1.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v2.1.1...@kcconfigs/tsconfig+v2.1.2) (2026-11-05)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 3.1.0

## [2.1.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v2.1.0...@kcconfigs/tsconfig+v2.1.1) (2026-11-05)


### Performance Improvements

* **deps:** bump @types/bun from 1.4.2 to 1.4.3 ([#274](https://github.com/kc-workspace/kcws/issues/274)) ([e33537a](https://github.com/kc-workspace/kcws/commit/e33537a54e04099ce4b4c51a3ff6e2e2c3ccaf32))
* **deps:** bump @types/node from 24.19.0 to 24.19.2 ([#268](https://github.com/kc-workspace/kcws/issues/268)) ([2f1b372](https://github.com/kc-workspace/kcws/commit/2f1b372b7ab3e8d3778cb01624c8edaf86777e81))

## [2.1.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v2.0.0...@kcconfigs/tsconfig+v2.1.0) (2026-10-12)


### Features

* **kcconfigs/tsconfig:** include all typescript files from root in bun preset ([#259](https://github.com/kc-workspace/kcws/issues/259)) ([c1aca40](https://github.com/kc-workspace/kcws/commit/c1aca400b7286527d67cae5d9adb8f9523240fc0))

## [2.0.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v1.1.8...@kcconfigs/tsconfig+v2.0.0) (2026-10-11)


### ⚠ BREAKING CHANGES

* **kcconfigs/tsconfig:** Require Node.js 22 or newer.

### Performance Improvements

* **deps:** bump @types/node from 24.13.3 to 24.19.0 ([#256](https://github.com/kc-workspace/kcws/issues/256)) ([c662bad](https://github.com/kc-workspace/kcws/commit/c662badf8e98b0a6828777959a965668e19f2c44))


### Miscellaneous Chores

* **kcconfigs/tsconfig:** require Node 22 ([b6b771c](https://github.com/kc-workspace/kcws/commit/b6b771c14599fbec5552473b9120151b759d5eb0))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kctypes/generic bumped to 3.0.0
  * devDependencies
    * @kcconfigs/biome bumped to 3.0.0
  * peerDependencies
    * @kctypes/generic bumped to 3.0.0

## [1.1.8](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v1.1.7...@kcconfigs/tsconfig+v1.1.8) (2026-09-14)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.6

## [1.1.7](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v1.1.6...@kcconfigs/tsconfig+v1.1.7) (2026-09-14)


### Performance Improvements

* **kcconfigs/tsconfig:** add lit support (https://lit.dev/) ([0cb7b74](https://github.com/kc-workspace/kcws/commit/0cb7b7407c3501ae0f3c4c11b7d7bf280d330569))

## [1.1.6](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v1.1.5...@kcconfigs/tsconfig+v1.1.6) (2026-09-14)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.7 to 2.5.11 ([#227](https://github.com/kc-workspace/kcws/issues/227)) ([25dcfae](https://github.com/kc-workspace/kcws/commit/25dcfae79543746f01a39a2d8463643d2d662926))
* **deps:** bump @types/bun from 1.3.14 to 1.4.0 ([#224](https://github.com/kc-workspace/kcws/issues/224)) ([ad74e83](https://github.com/kc-workspace/kcws/commit/ad74e8363b5c2f3c19dcb03bf07e623a27fdc294))


### Documentation

* **kcconfigs/tsconfig:** refresh docs ([42f497a](https://github.com/kc-workspace/kcws/commit/42f497aab25118e537d3ec62f8ad8622da6fab1a))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kctypes/generic bumped to 2.0.1
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.5
  * peerDependencies
    * @kctypes/generic bumped to 2.0.1

## [1.1.5](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v1.1.4...@kcconfigs/tsconfig+v1.1.5) (2026-08-25)


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kctypes/generic bumped to 2.0.0
  * peerDependencies
    * @kctypes/generic bumped to 2.0.0

## [1.1.4](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v1.1.3...@kcconfigs/tsconfig+v1.1.4) (2026-08-22)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.6 to 2.5.7 ([#205](https://github.com/kc-workspace/kcws/issues/205)) ([025fbd5](https://github.com/kc-workspace/kcws/commit/025fbd552f6166290dabbbc9a30fb91b5c819ffa))
* **kcconfigs/tsconfig:** no reason to ignore example, config, and test file on tsconfig ([1fdf964](https://github.com/kc-workspace/kcws/commit/1fdf9648727afdb5ff08531fa0db4914ebfcd1f6))


### Documentation

* **kcconfigs/tsconfig:** remove old todo annotation from readme ([b80b515](https://github.com/kc-workspace/kcws/commit/b80b5150cde1c7fd8a6dbc6d2cb957d627e0c7b4))


### Code Refactoring

* change scripts from `:check` to `check:*` ([e904cd2](https://github.com/kc-workspace/kcws/commit/e904cd268f9935c784a9693b1ec12dd60f5e5fa3))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.4

## [1.1.3](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v1.1.2...@kcconfigs/tsconfig+v1.1.3) (2026-08-02)


### Performance Improvements

* **deps:** upgrade biome from 2.5.3 to 2.5.6 ([dc5e4ef](https://github.com/kc-workspace/kcws/commit/dc5e4efb2a521538f7bb27be922390a4ed67d53c))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kctypes/generic bumped to 1.31.1
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.3
  * peerDependencies
    * @kctypes/generic bumped to 1.31.1

## [1.1.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v1.1.1...@kcconfigs/tsconfig+v1.1.2) (2026-07-28)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.2

## [1.1.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v1.1.0...@kcconfigs/tsconfig+v1.1.1) (2026-07-23)


### Performance Improvements

* **deps:** bump @biomejs/biome from 2.4.15 to 2.5.3 ([#171](https://github.com/kc-workspace/kcws/issues/171)) ([97638f0](https://github.com/kc-workspace/kcws/commit/97638f01c158a1a55c620edf1126480e314e783d))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.1

## [1.1.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v1.0.3...@kcconfigs/tsconfig+v1.1.0) (2026-07-23)


### Features

* **kcconfigs/tsconfig:** add bun feature and preset configs ([ccbf7f3](https://github.com/kc-workspace/kcws/commit/ccbf7f3d56cbc1f03dc37d69841d321796aec7b2))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kctypes/generic bumped to 1.31.0

## [1.0.3](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v1.0.2...@kcconfigs/tsconfig+v1.0.3) (2026-07-13)


### Documentation

* **kcconfigs/tsconfig:** add jscpd ignore markers to reduce false positives ([2b11147](https://github.com/kc-workspace/kcws/commit/2b111477af65a80c3ac882b23b12d35a02f0122f))
* **kcconfigs/tsconfig:** add React section to table of contents ([87a7335](https://github.com/kc-workspace/kcws/commit/87a73358aa58227b99b9bc6107333c806e87ce4d))
* **kcconfigs/tsconfig:** remove stale envs/node from example ([df26baf](https://github.com/kc-workspace/kcws/commit/df26baf6bdb061b1df7f59b2428cb486c2988ba0))


### Code Refactoring

* **kcconfigs/tsconfig:** relocate @kctypes/generic to tsconfig deps for TS 6 type resolution ([6a556ae](https://github.com/kc-workspace/kcws/commit/6a556aefb8872db0084fe43b5aa27e5f806f6d2b))
* **kcconfigs/tsconfig:** remove deprecated es5 target feature ([c35731f](https://github.com/kc-workspace/kcws/commit/c35731fdb3603064fa13d7ed1ee47ddaca899295))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.0

## [1.0.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v1.0.1...@kcconfigs/tsconfig+v1.0.2) (2026-07-06)


### Performance Improvements

* **deps:** bump @biomejs/biome from 2.4.10 to 2.4.15 ([#141](https://github.com/kc-workspace/kcws/issues/141)) ([dbbe17a](https://github.com/kc-workspace/kcws/commit/dbbe17a334f1ee2e43eb049ebeb0698c63e1d428))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.2

## [1.0.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v1.0.0...@kcconfigs/tsconfig+v1.0.1) (2026-06-02)


### Bugfixes

* **@kcconfigs/tsconfig:** exclude *.example.ts files from tsconfig and compile time ([acc32c2](https://github.com/kc-workspace/kcws/commit/acc32c2c97f002f81a547b0976aea2bcefc07a86))


### Documentation

* **kcconfigs/tsconfig:** add react preset and feature documentation ([de54af2](https://github.com/kc-workspace/kcws/commit/de54af2570635badbad50edf7034818fafc7b778))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.1

## [1.0.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v1.0.0-beta.1...@kcconfigs/tsconfig+v1.0.0) (2026-04-06)


### Miscellaneous Chores

* **kcconfigs/tsconfig:** force update v1.0.0-beta.1 =&gt; v1.0.0 ([df53073](https://github.com/kc-workspace/kcws/commit/df53073f38b1cc20d0afd8d922a59415a70fe2f3))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.0

## [1.0.0-beta.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v0.1.1...@kcconfigs/tsconfig+v1.0.0-beta.1) (2026-03-20)


### Features

* **kcconfigs/tsconfig:** update root preset with monorepo structure layout ([73dc55d](https://github.com/kc-workspace/kcws/commit/73dc55dbf3f95702fd469340b2234a84e1e1b192))


### Miscellaneous Chores

* **kcconfigs/tsconfig:** force update v0.1.1 =&gt; v1.0.0-beta.1 ([707ae11](https://github.com/kc-workspace/kcws/commit/707ae116a0e7f534c054a6d4eca827b34191919f))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.0-beta.1

## [0.1.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v0.1.0...@kcconfigs/tsconfig+v0.1.1) (2026-03-18)


### Features

* **kcconfigs/tsconfig:** add @types/node as default types ([d3a748d](https://github.com/kc-workspace/kcws/commit/d3a748d3deb77fdd8d721b9447738bb8c2dfee54))
* **kcconfigs/tsconfig:** add noDefaultTypes feature to disable default type from presets ([070d13b](https://github.com/kc-workspace/kcws/commit/070d13b96fbcc24f0fffd607b4337210e4e15c8a))


### Performance Improvements

* **deps:** bump tsdown from 0.18.4 to 0.20.1 ([#70](https://github.com/kc-workspace/kcws/issues/70)) ([24a3e06](https://github.com/kc-workspace/kcws/commit/24a3e0689e5b512d7a80fb6719387ab777662bb7))
* **deps:** update biome schema version from 2.3.10 to 2.4.6 across all packages ([909ff7e](https://github.com/kc-workspace/kcws/commit/909ff7ede64869a571dac9969169067e8d4b7fbc))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 0.2.2

## [0.1.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v0.1.0-beta.2...@kcconfigs/tsconfig+v0.1.0) (2026-01-13)


### ⚠ BREAKING CHANGES

* **kcconfigs/tsconfig:** remove default types and kctypes, user must install themselves
* **kcconfigs/tsconfig:** remove /default and use `@kcconfigs/tsconfig` instead

### Features

* **kcconfigs/tsconfig:** remove default types and kctypes, user must install themselves ([5f2989d](https://github.com/kc-workspace/kcws/commit/5f2989d1c091a3ae78f43ce5320ff232246e035f))
* **kcconfigs/tsconfig:** rewrite the config and utilize ts5.5 features ([cf661d5](https://github.com/kc-workspace/kcws/commit/cf661d5c52e23d4a3e6d0c3ea5fe33e7cbd56060))
* **kcconfigs/tsconfig:** utilize typescript v5.5 features to support relative from root config ([48cd74a](https://github.com/kc-workspace/kcws/commit/48cd74a3a0e4a5e64530a22865d8c5a2f948cf5e))


### Performance Improvements

* **kcconfigs/tsconfig:** remove /default and use `@kcconfigs/tsconfig` instead ([bfec7e6](https://github.com/kc-workspace/kcws/commit/bfec7e6ea78c38019b267376e2f576cd6c9b79d5))


### Bugfixes

* **kcconfigs/tsconfig:** move checkJs to features/js instead of base preset ([0316897](https://github.com/kc-workspace/kcws/commit/0316897d7533a2eddf6c5510c1eb59d7731e1341))
* **kcconfigs/tsconfig:** update docs ([89a39e1](https://github.com/kc-workspace/kcws/commit/89a39e1f30db14854bbfe56b2c8a5163db84d96d))


### Documentation

* add package version and changelog to documentation site ([722fab5](https://github.com/kc-workspace/kcws/commit/722fab5e2472b7d4e4fd5ba446c369f36bd1b4f1))
* **kcconfigs/tsconfig:** add readme for installation, usage, and example ([87e9069](https://github.com/kc-workspace/kcws/commit/87e90699de4f26bb0c4c934f30894b2b640fc060))


### Miscellaneous Chores

* **kcconfigs/tsconfig:** force update v0.1.0-beta.2 =&gt; v0.1.0 ([6a2d78d](https://github.com/kc-workspace/kcws/commit/6a2d78dec4efaaf9a816618a558179a39d6c4e15))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 0.2.1

## [0.1.0-beta.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/tsconfig+v0.1.0-beta.1...@kcconfigs/tsconfig+v0.1.0-beta.2) (2026-01-10)


### ⚠ BREAKING CHANGES

* **kcconfigs/biome:** Use @kcconfigs/biome instead of @kcconfigs/biome/default when use shared config

### Performance Improvements

* **kcconfigs/biome:** remove /default exports and add typedoc conditions ([5e1ab7d](https://github.com/kc-workspace/kcws/commit/5e1ab7d9be478fedbb29d2e68801c7689cd39882))


### Bugfixes

* **config:** update schema version from 2.3.8 to 2.3.10 across all biome configuration files ([751ee20](https://github.com/kc-workspace/kcws/commit/751ee207527ed05720ad415927e0b0f27bdf9bdf))


### Documentation

* update changelog to fix invalid url ([7f14bb5](https://github.com/kc-workspace/kcws/commit/7f14bb520342dc1dfb546a166bf64ef8a357451e))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 0.2.0

## 0.1.0-beta.1 (2025-12-28)


### Bugfixes

* update all `@kcconfigs` description so it trigger new deployment with new tag separator ([cf5be8c](https://github.com/kc-workspace/kcws/commit/cf5be8cc02fba8becb7e8f31fd6f3a741c0f0b95))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 0.1.1

## 0.1.0-beta.0 (2025-12-26)


### Features

* **core:** move all packages into packages/* directory ([58230cd](https://github.com/kc-workspace/kcws/commit/58230cd286d0dea953d232806c91508ebfc57701))


### Performance Improvements

* **kcconfigs/tsconfig:** include @kctypes/generic types by default ([b795bad](https://github.com/kc-workspace/kcws/commit/b795bad2ffe90ea3dfc80c3444cd7e88e9228e64))


### Bugfixes

* exclude node_modules from tsconfig to avoid parsing external dependency files ([2af05dc](https://github.com/kc-workspace/kcws/commit/2af05dcb910995551abf5141c153840710cea18f))
* homepage contains invalid url ([0ee37d6](https://github.com/kc-workspace/kcws/commit/0ee37d641fe5b04fb019099915c8aa3ddfed3be7))
* trigger re-release please ([65447a7](https://github.com/kc-workspace/kcws/commit/65447a776ed2f8638f6f35a4d00277d407143114))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 0.1.0
