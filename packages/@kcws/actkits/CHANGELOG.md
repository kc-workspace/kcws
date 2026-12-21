# Changelog

## [0.2.7](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.2.6...@kcws/actkits+v0.2.7) (2026-12-21)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.6.5 to 2.6.7 ([#308](https://github.com/kc-workspace/kcws/issues/308)) ([d87c60f](https://github.com/kc-workspace/kcws/commit/d87c60fff9bbdc54d9ba5fa3090c96dd3f4ce567))
* **deps-dev:** bump @biomejs/biome from 2.6.7 to 2.6.11 ([035863f](https://github.com/kc-workspace/kcws/commit/035863fe70598440cb971c0379d8798fc7d6594e))
* **deps-dev:** bump vitest packages from 5.1.0 to 5.1.2 ([83b6216](https://github.com/kc-workspace/kcws/commit/83b6216f31a66fdf3c6483d0a6c2cc182bd7587b))
* **deps:** batch dependency upgrades and audit fixes ([5846ddd](https://github.com/kc-workspace/kcws/commit/5846ddddb73f63e88e8c499e5dd2999af5071367))
* **deps:** bump tsdown and @tsdown/css from 0.23.5 to 0.23.11 ([85b3c22](https://github.com/kc-workspace/kcws/commit/85b3c228285ffce72bb0a0c78f7f781c4aa56c0b))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.3
    * @kcconfigs/tsconfig bumped to 2.1.6
    * @kcconfigs/tsdown bumped to 0.4.7
    * @kcconfigs/vitest bumped to 0.4.7

## [0.2.6](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.2.5...@kcws/actkits+v0.2.6) (2026-11-06)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.2
    * @kcconfigs/tsconfig bumped to 2.1.5
    * @kcconfigs/tsdown bumped to 0.4.6
    * @kcconfigs/vitest bumped to 0.4.6

## [0.2.5](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.2.4...@kcws/actkits+v0.2.5) (2026-11-05)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.1
    * @kcconfigs/tsconfig bumped to 2.1.4
    * @kcconfigs/tsdown bumped to 0.4.5
    * @kcconfigs/vitest bumped to 0.4.5

## [0.2.4](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.4.0...@kcws/actkits+v0.2.4) (2026-11-05)


### ⚠ BREAKING CHANGES

* **kcconfigs/biome:** requires Biome 2.6.0 or newer. Extend presets as @kcconfigs/biome/configs/<name> instead of @kcconfigs/biome or @kcconfigs/biome/<name>.
* **deps-dev:** requires vitest ^5.0.0 (and vite as its peer dependency).
* **kcws/actkits:** Require Node.js 22 or newer.

### Features

* **kcconfigs/biome:** enable bracket spacing for objects ([#288](https://github.com/kc-workspace/kcws/issues/288)) ([f5769dc](https://github.com/kc-workspace/kcws/commit/f5769dcbc3d21f1589834e01a5bef32b44688c28))
* **kcconfigs/biome:** publish presets through a Biome manifest ([56d882b](https://github.com/kc-workspace/kcws/commit/56d882bc43e081ec9dc8c4b341ae870d16337765))
* **kcws/actkits:** add json/yaml string and file ztypes ([bae7726](https://github.com/kc-workspace/kcws/commit/bae77266f34b25077777f2f83bb93c9ccd00a784))


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.15 to 2.6.2 ([169a69d](https://github.com/kc-workspace/kcws/commit/169a69df4a9259db4bb83b9b15c3d02d57f987ad))
* **deps-dev:** bump @biomejs/biome from 2.5.6 to 2.5.7 ([#205](https://github.com/kc-workspace/kcws/issues/205)) ([025fbd5](https://github.com/kc-workspace/kcws/commit/025fbd552f6166290dabbbc9a30fb91b5c819ffa))
* **deps-dev:** bump @biomejs/biome from 2.5.7 to 2.5.11 ([#227](https://github.com/kc-workspace/kcws/issues/227)) ([25dcfae](https://github.com/kc-workspace/kcws/commit/25dcfae79543746f01a39a2d8463643d2d662926))
* **deps-dev:** bump biome, vitest, tsdown and dev tooling ([b396c8c](https://github.com/kc-workspace/kcws/commit/b396c8c4d500142b6ee41d8d993f7a6aa9a0bdda))
* **deps:** bump @biomejs/biome from 2.4.15 to 2.5.3 ([#171](https://github.com/kc-workspace/kcws/issues/171)) ([97638f0](https://github.com/kc-workspace/kcws/commit/97638f01c158a1a55c620edf1126480e314e783d))
* **deps:** bump the commitlint group across 1 directory with 4 updates ([#168](https://github.com/kc-workspace/kcws/issues/168)) ([68ce0be](https://github.com/kc-workspace/kcws/commit/68ce0be74f6d1d450b52dade886d04ff3885c6c8))
* **deps:** bump the vitest group across 1 directory with 3 updates ([#188](https://github.com/kc-workspace/kcws/issues/188)) ([9159e1b](https://github.com/kc-workspace/kcws/commit/9159e1b1b9e192ee93b1528a45b8d4f13b2c35bd))
* **deps:** bump the vitest group across 1 directory with 4 updates ([#219](https://github.com/kc-workspace/kcws/issues/219)) ([9f02e3e](https://github.com/kc-workspace/kcws/commit/9f02e3e8c28d3f6353d10f9e0b067963e4ca5abd))
* **deps:** bump zod from 4.3.6 to 4.4.3 ([#172](https://github.com/kc-workspace/kcws/issues/172)) ([19c3c99](https://github.com/kc-workspace/kcws/commit/19c3c99e52b1dfc16ee108a51232d11c2e24bf96))
* **deps:** bump zod from 4.4.3 to 4.6.5 ([#255](https://github.com/kc-workspace/kcws/issues/255)) ([aeee6fe](https://github.com/kc-workspace/kcws/commit/aeee6fefd47d4b4a4cc9d14da5db58b1c8bed34e))
* **deps:** bump zod from 4.6.5 to 4.6.7 ([#277](https://github.com/kc-workspace/kcws/issues/277)) ([20d6a9b](https://github.com/kc-workspace/kcws/commit/20d6a9b905776af29beca0f45fca7ee8e4ee3a5e))
* **deps:** upgrade biome from 2.5.3 to 2.5.6 ([dc5e4ef](https://github.com/kc-workspace/kcws/commit/dc5e4efb2a521538f7bb27be922390a4ed67d53c))


### Bugfixes

* **kcws/actkits:** refine parseInput env precedence ([0f0abdf](https://github.com/kc-workspace/kcws/commit/0f0abdfe3d616f85b29bcbd584774088edef66f2))


### Documentation

* **kcws/actkits:** add README ([fd3030b](https://github.com/kc-workspace/kcws/commit/fd3030b0eea1aa851e70352f143ae6994dd33bbc))


### Code Refactoring

* change scripts from `:check` to `check:*` ([e904cd2](https://github.com/kc-workspace/kcws/commit/e904cd268f9935c784a9693b1ec12dd60f5e5fa3))
* **kcws/actkits:** pass Number directly to map in zNumberArray ([cf7f83f](https://github.com/kc-workspace/kcws/commit/cf7f83ffb8ffc534c9937f8d31b12867ac0b80d5))
* **kcws/actkits:** replace createFileObjectParser with createObjectParser in zJsonFile and zYamlFile ([bc8e067](https://github.com/kc-workspace/kcws/commit/bc8e06711ee14d18e055ef46238618f305c782a7))
* use barrel import for plugins and remove empty defineConfig option ([9474fd0](https://github.com/kc-workspace/kcws/commit/9474fd0c9668bad18d259a49ac0c727f21112642))


### Miscellaneous Chores

* **deps-dev:** migrate to Vitest 5 ([#253](https://github.com/kc-workspace/kcws/issues/253)) ([d443847](https://github.com/kc-workspace/kcws/commit/d443847eb69177469110f0da19cb9ada8fad8f18))
* **kcws/actkits:** force update v0.4.0 =&gt; v0.2.4 ([1e029b6](https://github.com/kc-workspace/kcws/commit/1e029b643ac60344e471be7bf23127ecca2f5a46))
* **kcws/actkits:** require Node 22 ([3743028](https://github.com/kc-workspace/kcws/commit/3743028cd657884fa81e84748796feb97eb6f28e))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.0
    * @kcconfigs/tsconfig bumped to 2.1.3
    * @kcconfigs/tsdown bumped to 0.4.4
    * @kcconfigs/vitest bumped to 0.4.4

## [0.2.3](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.2.2...@kcws/actkits+v0.2.3) (2026-11-05)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 3.1.0
    * @kcconfigs/tsconfig bumped to 2.1.2
    * @kcconfigs/tsdown bumped to 0.4.3
    * @kcconfigs/vitest bumped to 0.4.3

## [0.2.2](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.2.1...@kcws/actkits+v0.2.2) (2026-11-05)


### Performance Improvements

* **deps:** bump zod from 4.6.5 to 4.6.7 ([#277](https://github.com/kc-workspace/kcws/issues/277)) ([20d6a9b](https://github.com/kc-workspace/kcws/commit/20d6a9b905776af29beca0f45fca7ee8e4ee3a5e))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/tsconfig bumped to 2.1.1
    * @kcconfigs/tsdown bumped to 0.4.2
    * @kcconfigs/vitest bumped to 0.4.2

## [0.2.1](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.2.0...@kcws/actkits+v0.2.1) (2026-10-12)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/tsconfig bumped to 2.1.0
    * @kcconfigs/tsdown bumped to 0.4.1
    * @kcconfigs/vitest bumped to 0.4.1

## [0.2.0](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.1.14...@kcws/actkits+v0.2.0) (2026-10-11)


### ⚠ BREAKING CHANGES

* **deps-dev:** requires vitest ^5.0.0 (and vite as its peer dependency).
* **kcws/actkits:** Require Node.js 22 or newer.

### Performance Improvements

* **deps:** bump zod from 4.4.3 to 4.6.5 ([#255](https://github.com/kc-workspace/kcws/issues/255)) ([aeee6fe](https://github.com/kc-workspace/kcws/commit/aeee6fefd47d4b4a4cc9d14da5db58b1c8bed34e))


### Miscellaneous Chores

* **deps-dev:** migrate to Vitest 5 ([#253](https://github.com/kc-workspace/kcws/issues/253)) ([d443847](https://github.com/kc-workspace/kcws/commit/d443847eb69177469110f0da19cb9ada8fad8f18))
* **kcws/actkits:** require Node 22 ([3743028](https://github.com/kc-workspace/kcws/commit/3743028cd657884fa81e84748796feb97eb6f28e))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 3.0.0
    * @kcconfigs/tsconfig bumped to 2.0.0
    * @kcconfigs/tsdown bumped to 0.4.0
    * @kcconfigs/vitest bumped to 0.4.0

## [0.1.14](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.1.13...@kcws/actkits+v0.1.14) (2026-10-04)


### Code Refactoring

* **kcws/actkits:** pass Number directly to map in zNumberArray ([cf7f83f](https://github.com/kc-workspace/kcws/commit/cf7f83ffb8ffc534c9937f8d31b12867ac0b80d5))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/vitest bumped to 0.3.5
    * @kcconfigs/tsdown bumped to 0.3.1

## [0.1.13](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.1.12...@kcws/actkits+v0.1.13) (2026-09-18)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/vitest bumped to 0.3.4
    * @kcconfigs/tsdown bumped to 0.3.0

## [0.1.12](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.1.11...@kcws/actkits+v0.1.12) (2026-09-14)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.6
    * @kcconfigs/vitest bumped to 0.3.3
    * @kcconfigs/tsconfig bumped to 1.1.8
    * @kcconfigs/tsdown bumped to 0.2.11

## [0.1.11](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.1.10...@kcws/actkits+v0.1.11) (2026-09-14)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/vitest bumped to 0.3.2
    * @kcconfigs/tsconfig bumped to 1.1.7
    * @kcconfigs/tsdown bumped to 0.2.10

## [0.1.10](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.1.9...@kcws/actkits+v0.1.10) (2026-09-14)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.7 to 2.5.11 ([#227](https://github.com/kc-workspace/kcws/issues/227)) ([25dcfae](https://github.com/kc-workspace/kcws/commit/25dcfae79543746f01a39a2d8463643d2d662926))
* **deps:** bump the vitest group across 1 directory with 4 updates ([#219](https://github.com/kc-workspace/kcws/issues/219)) ([9f02e3e](https://github.com/kc-workspace/kcws/commit/9f02e3e8c28d3f6353d10f9e0b067963e4ca5abd))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.5
    * @kcconfigs/vitest bumped to 0.3.1
    * @kcconfigs/tsconfig bumped to 1.1.6
    * @kcconfigs/tsdown bumped to 0.2.9

## [0.1.9](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.1.8...@kcws/actkits+v0.1.9) (2026-08-25)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/vitest bumped to 0.3.0
    * @kcconfigs/tsconfig bumped to 1.1.5
    * @kcconfigs/tsdown bumped to 0.2.8

## [0.1.8](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.1.7...@kcws/actkits+v0.1.8) (2026-08-22)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.6 to 2.5.7 ([#205](https://github.com/kc-workspace/kcws/issues/205)) ([025fbd5](https://github.com/kc-workspace/kcws/commit/025fbd552f6166290dabbbc9a30fb91b5c819ffa))


### Code Refactoring

* change scripts from `:check` to `check:*` ([e904cd2](https://github.com/kc-workspace/kcws/commit/e904cd268f9935c784a9693b1ec12dd60f5e5fa3))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.4
    * @kcconfigs/vitest bumped to 0.2.2
    * @kcconfigs/tsconfig bumped to 1.1.4
    * @kcconfigs/tsdown bumped to 0.2.7

## [0.1.7](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.1.6...@kcws/actkits+v0.1.7) (2026-08-02)


### Performance Improvements

* **deps:** bump the vitest group across 1 directory with 3 updates ([#188](https://github.com/kc-workspace/kcws/issues/188)) ([9159e1b](https://github.com/kc-workspace/kcws/commit/9159e1b1b9e192ee93b1528a45b8d4f13b2c35bd))
* **deps:** upgrade biome from 2.5.3 to 2.5.6 ([dc5e4ef](https://github.com/kc-workspace/kcws/commit/dc5e4efb2a521538f7bb27be922390a4ed67d53c))


### Documentation

* **kcws/actkits:** add README ([fd3030b](https://github.com/kc-workspace/kcws/commit/fd3030b0eea1aa851e70352f143ae6994dd33bbc))


### Code Refactoring

* use barrel import for plugins and remove empty defineConfig option ([9474fd0](https://github.com/kc-workspace/kcws/commit/9474fd0c9668bad18d259a49ac0c727f21112642))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.3
    * @kcconfigs/vitest bumped to 0.2.1
    * @kcconfigs/tsconfig bumped to 1.1.3
    * @kcconfigs/tsdown bumped to 0.2.6

## [0.1.6](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.1.5...@kcws/actkits+v0.1.6) (2026-07-28)


### Features

* **kcws/actkits:** add json/yaml string and file ztypes ([bae7726](https://github.com/kc-workspace/kcws/commit/bae77266f34b25077777f2f83bb93c9ccd00a784))


### Code Refactoring

* **kcws/actkits:** replace createFileObjectParser with createObjectParser in zJsonFile and zYamlFile ([bc8e067](https://github.com/kc-workspace/kcws/commit/bc8e06711ee14d18e055ef46238618f305c782a7))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.2
    * @kcconfigs/vitest bumped to 0.2.0
    * @kcconfigs/tsconfig bumped to 1.1.2
    * @kcconfigs/tsdown bumped to 0.2.5

## [0.1.5](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.1.4...@kcws/actkits+v0.1.5) (2026-07-23)


### Performance Improvements

* **deps:** bump @biomejs/biome from 2.4.15 to 2.5.3 ([#171](https://github.com/kc-workspace/kcws/issues/171)) ([97638f0](https://github.com/kc-workspace/kcws/commit/97638f01c158a1a55c620edf1126480e314e783d))
* **deps:** bump the commitlint group across 1 directory with 4 updates ([#168](https://github.com/kc-workspace/kcws/issues/168)) ([68ce0be](https://github.com/kc-workspace/kcws/commit/68ce0be74f6d1d450b52dade886d04ff3885c6c8))


### Bugfixes

* **kcws/actkits:** refine parseInput env precedence ([0f0abdf](https://github.com/kc-workspace/kcws/commit/0f0abdfe3d616f85b29bcbd584774088edef66f2))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.1
    * @kcconfigs/vitest bumped to 0.1.2-beta.9
    * @kcconfigs/tsconfig bumped to 1.1.1
    * @kcconfigs/tsdown bumped to 0.2.4

## [0.1.4](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.1.3...@kcws/actkits+v0.1.4) (2026-07-23)


### Performance Improvements

* **deps:** bump zod from 4.3.6 to 4.4.3 ([#172](https://github.com/kc-workspace/kcws/issues/172)) ([19c3c99](https://github.com/kc-workspace/kcws/commit/19c3c99e52b1dfc16ee108a51232d11c2e24bf96))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/vitest bumped to 0.1.2-beta.8
    * @kcconfigs/tsconfig bumped to 1.1.0
    * @kcconfigs/tsdown bumped to 0.2.3

## [0.1.3](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.1.2...@kcws/actkits+v0.1.3) (2026-07-13)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/vitest bumped to 0.1.2-beta.7
    * @kcconfigs/tsdown bumped to 0.2.2

## [0.1.2](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.1.1...@kcws/actkits+v0.1.2) (2026-07-13)


### Performance Improvements

* **kcconfigs/tsdown:** migrate all dependent to new plugin structure ([55862c3](https://github.com/kc-workspace/kcws/commit/55862c39506ae6ba08e0d98029fcb71c5191b075))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.0
    * @kcconfigs/vitest bumped to 0.1.2-beta.6
    * @kcconfigs/tsconfig bumped to 1.0.3
    * @kcconfigs/tsdown bumped to 0.2.1

## [0.1.1](https://github.com/kc-workspace/kcws/compare/@kcws/actkits+v0.1.0...@kcws/actkits+v0.1.1) (2026-07-06)


### Performance Improvements

* **deps:** bump @biomejs/biome from 2.4.10 to 2.4.15 ([#141](https://github.com/kc-workspace/kcws/issues/141)) ([dbbe17a](https://github.com/kc-workspace/kcws/commit/dbbe17a334f1ee2e43eb049ebeb0698c63e1d428))
* **deps:** bump zod from 3.23.8 to 4.3.6 ([#146](https://github.com/kc-workspace/kcws/issues/146)) ([5d77bc1](https://github.com/kc-workspace/kcws/commit/5d77bc15e511e249c05c7135d45c88299c4666a7))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.2
    * @kcconfigs/vitest bumped to 0.1.2-beta.5
    * @kcconfigs/tsconfig bumped to 1.0.2
    * @kcconfigs/tsdown bumped to 0.2.0

## 0.1.0 (2026-06-02)


### Features

* **kcws/actkits:** add context ns with some utilities ([70131df](https://github.com/kc-workspace/kcws/commit/70131df51151c3d686ecff9d96601ed10a587f77))
* **kcws/actkits:** add dependencies and support import `@kcws/actkits/input` ([99b4997](https://github.com/kc-workspace/kcws/commit/99b49976c65dd9c480b12ff4e3ddc2d7b5ef0e19))
* **kcws/actkits:** add github-actions toolkit for create github actions ([40a4a1d](https://github.com/kc-workspace/kcws/commit/40a4a1ddfd9ddc6a50ff46ec4495bd071524c0e6))
* **kcws/actkits:** add setOutput helper ([c2d0c9e](https://github.com/kc-workspace/kcws/commit/c2d0c9e6190cad9f2d138e1baedcc76aa0d9b10d))
* **kcws/actkits:** add setOutputs helper ([2c33542](https://github.com/kc-workspace/kcws/commit/2c3354289e4922ea94ed195d91957c5f23ba5e6a))
* **kcws/actkits:** add ztypes helper to help create wellknown types using zod ([3fba767](https://github.com/kc-workspace/kcws/commit/3fba767da4ad09c23ec4a59750e31f744ba7b492))
* **kcws/actkits:** implement getEnv and parseInput functions with examples and tests ([c98dc26](https://github.com/kc-workspace/kcws/commit/c98dc2621e308a0acbaf13cc727091c61e81e9db))


### Performance Improvements

* **deps:** bump tsdown from 0.20.3 to 0.22.0 ([#131](https://github.com/kc-workspace/kcws/issues/131)) ([d1782f8](https://github.com/kc-workspace/kcws/commit/d1782f850e1dd62ad1de4d52eba9ad322c946833))
* **kcws/actkits:** actionkit didn't support cjs format ([99ea475](https://github.com/kc-workspace/kcws/commit/99ea475c74b529e9c27ed608945d5489ca282c9a))
* **kcws/actkits:** add re-exports on root index file ([6004aaf](https://github.com/kc-workspace/kcws/commit/6004aafefdff61ad1087d66d20deed645c0e3c7b))
* **kcws/actkits:** remove cjs ([422ead5](https://github.com/kc-workspace/kcws/commit/422ead53122b31e333259e852057c1ed2136c59a))


### Bugfixes

* **kcws/actkits:** actkits is nodejs app ([fae240f](https://github.com/kc-workspace/kcws/commit/fae240f0b948ca54a8f8b46686e5d5fa9e3bc3a0))
* **kcws/actkits:** fix check error ([ea6b374](https://github.com/kc-workspace/kcws/commit/ea6b3748682e48392bb4cc57e3c04de6b03a3114))
* **kcws/actkits:** fix missing input entry from tsdown ([cca2dbc](https://github.com/kc-workspace/kcws/commit/cca2dbcf282fb3dce3e55720bc6c27ed41efa66a))
* **kcws/actkits:** only build esm on @kcws/actkits package ([e039c8b](https://github.com/kc-workspace/kcws/commit/e039c8b12d253fff17559f8f549ffd55ee0d24eb))
* **kcws/actkits:** update jscpd errors ([2d8d2eb](https://github.com/kc-workspace/kcws/commit/2d8d2eb3208a1794311cc6d7096ede587325012c))
* trigger re-release please ([65447a7](https://github.com/kc-workspace/kcws/commit/65447a776ed2f8638f6f35a4d00277d407143114))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.1
    * @kcconfigs/vitest bumped to 0.1.2-beta.4
    * @kcconfigs/tsconfig bumped to 1.0.1
    * @kcconfigs/tsdown bumped to 0.1.2-beta.5
