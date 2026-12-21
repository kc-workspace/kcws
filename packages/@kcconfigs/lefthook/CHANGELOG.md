# Changelog

## [0.2.5](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.2.4...@kcconfigs/lefthook+v0.2.5) (2026-12-21)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.6.5 to 2.6.7 ([#308](https://github.com/kc-workspace/kcws/issues/308)) ([d87c60f](https://github.com/kc-workspace/kcws/commit/d87c60fff9bbdc54d9ba5fa3090c96dd3f4ce567))
* **deps-dev:** bump @biomejs/biome from 2.6.7 to 2.6.11 ([035863f](https://github.com/kc-workspace/kcws/commit/035863fe70598440cb971c0379d8798fc7d6594e))
* **deps:** batch dependency upgrades and audit fixes ([5846ddd](https://github.com/kc-workspace/kcws/commit/5846ddddb73f63e88e8c499e5dd2999af5071367))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.3

## [0.2.4](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.2.3...@kcconfigs/lefthook+v0.2.4) (2026-11-06)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.2

## [0.2.3](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.2.2...@kcconfigs/lefthook+v0.2.3) (2026-11-05)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.1

## [0.2.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.4.0...@kcconfigs/lefthook+v0.2.2) (2026-11-05)


### ⚠ BREAKING CHANGES

* **kcconfigs/biome:** requires Biome 2.6.0 or newer. Extend presets as @kcconfigs/biome/configs/<name> instead of @kcconfigs/biome or @kcconfigs/biome/<name>.
* **kcconfigs/lefthook:** Require Node.js 22 or newer.

### Features

* **kcconfigs/biome:** publish presets through a Biome manifest ([56d882b](https://github.com/kc-workspace/kcws/commit/56d882bc43e081ec9dc8c4b341ae870d16337765))


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.15 to 2.6.2 ([169a69d](https://github.com/kc-workspace/kcws/commit/169a69df4a9259db4bb83b9b15c3d02d57f987ad))
* **deps-dev:** bump @biomejs/biome from 2.5.6 to 2.5.7 ([#205](https://github.com/kc-workspace/kcws/issues/205)) ([025fbd5](https://github.com/kc-workspace/kcws/commit/025fbd552f6166290dabbbc9a30fb91b5c819ffa))
* **deps-dev:** bump @biomejs/biome from 2.5.7 to 2.5.11 ([#227](https://github.com/kc-workspace/kcws/issues/227)) ([25dcfae](https://github.com/kc-workspace/kcws/commit/25dcfae79543746f01a39a2d8463643d2d662926))
* **deps-dev:** bump biome, vitest, tsdown and dev tooling ([b396c8c](https://github.com/kc-workspace/kcws/commit/b396c8c4d500142b6ee41d8d993f7a6aa9a0bdda))
* **deps:** bump @biomejs/biome from 2.4.15 to 2.5.3 ([#171](https://github.com/kc-workspace/kcws/issues/171)) ([97638f0](https://github.com/kc-workspace/kcws/commit/97638f01c158a1a55c620edf1126480e314e783d))
* **deps:** upgrade biome from 2.5.3 to 2.5.6 ([dc5e4ef](https://github.com/kc-workspace/kcws/commit/dc5e4efb2a521538f7bb27be922390a4ed67d53c))
* **kcconfigs/lefthook:** add features/debug.yaml for debugging output ([79d920b](https://github.com/kc-workspace/kcws/commit/79d920b9343a1fa3b4dd5d89af8a19b2af285faa))
* **kcconfigs/lefthook:** add peerDependencies to lefthook with v2 or higher ([54c2e53](https://github.com/kc-workspace/kcws/commit/54c2e53e1e906b268e0a756a67e62462bc7acfd5))


### Bugfixes

* **kcconfigs/lefthook:** pre-push never include change file due to wrong variable name ([54cbb2f](https://github.com/kc-workspace/kcws/commit/54cbb2fc3fff21bf95164e15757ffe98ad041241))


### Documentation

* format table ([8f2c2ce](https://github.com/kc-workspace/kcws/commit/8f2c2ceacf06ad8514502c50db7f5ae80848063a))
* **kcconfigs/lefthook:** refresh docs ([4109718](https://github.com/kc-workspace/kcws/commit/41097180073bfed6d7d95415cef0fd3518d36c3e))
* **kcconfigs/lefthook:** simplify hook import paths and update docs tables ([13717eb](https://github.com/kc-workspace/kcws/commit/13717ebd4c86dc0800811d6d2d9ff8e8837cc3b9))


### Code Refactoring

* change scripts from `:check` to `check:*` ([e904cd2](https://github.com/kc-workspace/kcws/commit/e904cd268f9935c784a9693b1ec12dd60f5e5fa3))


### Miscellaneous Chores

* **kcconfigs/lefthook:** force update v0.4.0 =&gt; v0.2.2 ([ac7ac27](https://github.com/kc-workspace/kcws/commit/ac7ac27ce162c2d4e8690faf293c794b008f61a9))
* **kcconfigs/lefthook:** require Node 22 ([81bd12c](https://github.com/kc-workspace/kcws/commit/81bd12cc9abbdc6247e97fba8732e7b08915f872))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.0

## [0.2.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.2.0...@kcconfigs/lefthook+v0.2.1) (2026-11-05)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 3.1.0

## [0.2.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.1.10...@kcconfigs/lefthook+v0.2.0) (2026-10-11)


### ⚠ BREAKING CHANGES

* **kcconfigs/lefthook:** Require Node.js 22 or newer.

### Performance Improvements

* **kcconfigs/lefthook:** add peerDependencies to lefthook with v2 or higher ([54c2e53](https://github.com/kc-workspace/kcws/commit/54c2e53e1e906b268e0a756a67e62462bc7acfd5))


### Miscellaneous Chores

* **kcconfigs/lefthook:** require Node 22 ([81bd12c](https://github.com/kc-workspace/kcws/commit/81bd12cc9abbdc6247e97fba8732e7b08915f872))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 3.0.0

## [0.1.10](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.1.9...@kcconfigs/lefthook+v0.1.10) (2026-09-14)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.6

## [0.1.9](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.1.8...@kcconfigs/lefthook+v0.1.9) (2026-09-14)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.7 to 2.5.11 ([#227](https://github.com/kc-workspace/kcws/issues/227)) ([25dcfae](https://github.com/kc-workspace/kcws/commit/25dcfae79543746f01a39a2d8463643d2d662926))


### Bugfixes

* **kcconfigs/lefthook:** pre-push never include change file due to wrong variable name ([54cbb2f](https://github.com/kc-workspace/kcws/commit/54cbb2fc3fff21bf95164e15757ffe98ad041241))


### Documentation

* **kcconfigs/lefthook:** refresh docs ([4109718](https://github.com/kc-workspace/kcws/commit/41097180073bfed6d7d95415cef0fd3518d36c3e))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.5

## [0.1.8](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.1.7...@kcconfigs/lefthook+v0.1.8) (2026-08-22)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.6 to 2.5.7 ([#205](https://github.com/kc-workspace/kcws/issues/205)) ([025fbd5](https://github.com/kc-workspace/kcws/commit/025fbd552f6166290dabbbc9a30fb91b5c819ffa))
* **kcconfigs/lefthook:** add features/debug.yaml for debugging output ([79d920b](https://github.com/kc-workspace/kcws/commit/79d920b9343a1fa3b4dd5d89af8a19b2af285faa))


### Code Refactoring

* change scripts from `:check` to `check:*` ([e904cd2](https://github.com/kc-workspace/kcws/commit/e904cd268f9935c784a9693b1ec12dd60f5e5fa3))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.4

## [0.1.7](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.1.6...@kcconfigs/lefthook+v0.1.7) (2026-08-02)


### Performance Improvements

* **deps:** upgrade biome from 2.5.3 to 2.5.6 ([dc5e4ef](https://github.com/kc-workspace/kcws/commit/dc5e4efb2a521538f7bb27be922390a4ed67d53c))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.3

## [0.1.6](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.1.5...@kcconfigs/lefthook+v0.1.6) (2026-07-28)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.2

## [0.1.5](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.1.4...@kcconfigs/lefthook+v0.1.5) (2026-07-23)


### Performance Improvements

* **deps:** bump @biomejs/biome from 2.4.15 to 2.5.3 ([#171](https://github.com/kc-workspace/kcws/issues/171)) ([97638f0](https://github.com/kc-workspace/kcws/commit/97638f01c158a1a55c620edf1126480e314e783d))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.1

## [0.1.4](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.1.3...@kcconfigs/lefthook+v0.1.4) (2026-07-13)


### Documentation

* format table ([8f2c2ce](https://github.com/kc-workspace/kcws/commit/8f2c2ceacf06ad8514502c50db7f5ae80848063a))
* **kcconfigs/lefthook:** simplify hook import paths and update docs tables ([13717eb](https://github.com/kc-workspace/kcws/commit/13717ebd4c86dc0800811d6d2d9ff8e8837cc3b9))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.0

## [0.1.3](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.1.2...@kcconfigs/lefthook+v0.1.3) (2026-07-06)


### Performance Improvements

* **deps:** bump @biomejs/biome from 2.4.10 to 2.4.15 ([#141](https://github.com/kc-workspace/kcws/issues/141)) ([dbbe17a](https://github.com/kc-workspace/kcws/commit/dbbe17a334f1ee2e43eb049ebeb0698c63e1d428))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.2

## [0.1.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.1.1...@kcconfigs/lefthook+v0.1.2) (2026-06-02)


### Performance Improvements

* **kcconfigs/lefthook:** add new textlint on commit-msg hook ([1102814](https://github.com/kc-workspace/kcws/commit/1102814014ad5cbcfffac6e57879462066b4db03))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.1

## [0.1.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/lefthook+v0.1.0...@kcconfigs/lefthook+v0.1.1) (2026-04-06)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.0

## 0.1.0 (2026-03-20)


### Features

* **kcconfigs/lefthook:** add custom hooks ([23fd7e3](https://github.com/kc-workspace/kcws/commit/23fd7e389ed20fd1affb691790137a081103dfd0))
* **kcconfigs/lefthook:** add pre-push hook definitions for biome and type-check ([3155e4e](https://github.com/kc-workspace/kcws/commit/3155e4ed3b9849b29f8a97d1bdc8041e51e29e2f))
* **kcconfigs/lefthook:** initiate new lefthook package (WIP) ([029b023](https://github.com/kc-workspace/kcws/commit/029b02309bb3cd1b60ce3a3508ae5065b635effd))


### Performance Improvements

* **kcconfigs/lefthook:** add pre-push hook for linting markdown and text files ([91e4d17](https://github.com/kc-workspace/kcws/commit/91e4d176a19de26df0924c091dd1e285df085e85))


### Bugfixes

* trigger re-release please ([65447a7](https://github.com/kc-workspace/kcws/commit/65447a776ed2f8638f6f35a4d00277d407143114))


### Documentation

* **kcconfigs/lefthook:** add package README ([79ba0d8](https://github.com/kc-workspace/kcws/commit/79ba0d8f29aea77f7e0ac29818393ad013110cd0))
* **kcconfigs/lefthook:** fix typo in README ([4a9c9ef](https://github.com/kc-workspace/kcws/commit/4a9c9efe8a1eadb08a7509af722814b36e05b9e7))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.0-beta.1
