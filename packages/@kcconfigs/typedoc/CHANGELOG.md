# Changelog

## [0.4.7](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.4.6...@kcconfigs/typedoc+v0.4.7) (2026-12-21)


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

## [0.4.6](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.4.5...@kcconfigs/typedoc+v0.4.6) (2026-11-06)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.2
    * @kcconfigs/tsconfig bumped to 2.1.5
    * @kcconfigs/tsdown bumped to 0.4.6
    * @kcconfigs/vitest bumped to 0.4.6

## [0.4.5](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.4.4...@kcconfigs/typedoc+v0.4.5) (2026-11-05)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.1
    * @kcconfigs/tsconfig bumped to 2.1.4
    * @kcconfigs/tsdown bumped to 0.4.5
    * @kcconfigs/vitest bumped to 0.4.5

## [0.4.4](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.3.0...@kcconfigs/typedoc+v0.4.4) (2026-11-05)


### ⚠ BREAKING CHANGES

* **kcconfigs/biome:** requires Biome 2.6.0 or newer. Extend presets as @kcconfigs/biome/configs/<name> instead of @kcconfigs/biome or @kcconfigs/biome/<name>.
* **deps-dev:** requires vitest ^5.0.0 (and vite as its peer dependency).
* **kcconfigs/typedoc:** Require Node.js 22 or newer.

### Features

* **kcconfigs/biome:** enable bracket spacing for objects ([#288](https://github.com/kc-workspace/kcws/issues/288)) ([f5769dc](https://github.com/kc-workspace/kcws/commit/f5769dcbc3d21f1589834e01a5bef32b44688c28))
* **kcconfigs/biome:** publish presets through a Biome manifest ([56d882b](https://github.com/kc-workspace/kcws/commit/56d882bc43e081ec9dc8c4b341ae870d16337765))


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.15 to 2.6.2 ([169a69d](https://github.com/kc-workspace/kcws/commit/169a69df4a9259db4bb83b9b15c3d02d57f987ad))
* **deps-dev:** bump @biomejs/biome from 2.5.6 to 2.5.7 ([#205](https://github.com/kc-workspace/kcws/issues/205)) ([025fbd5](https://github.com/kc-workspace/kcws/commit/025fbd552f6166290dabbbc9a30fb91b5c819ffa))
* **deps-dev:** bump @biomejs/biome from 2.5.7 to 2.5.11 ([#227](https://github.com/kc-workspace/kcws/issues/227)) ([25dcfae](https://github.com/kc-workspace/kcws/commit/25dcfae79543746f01a39a2d8463643d2d662926))
* **deps-dev:** bump biome, vitest, tsdown and dev tooling ([b396c8c](https://github.com/kc-workspace/kcws/commit/b396c8c4d500142b6ee41d8d993f7a6aa9a0bdda))
* **deps:** bump the vitest group across 1 directory with 3 updates ([#188](https://github.com/kc-workspace/kcws/issues/188)) ([9159e1b](https://github.com/kc-workspace/kcws/commit/9159e1b1b9e192ee93b1528a45b8d4f13b2c35bd))
* **deps:** bump the vitest group across 1 directory with 4 updates ([#219](https://github.com/kc-workspace/kcws/issues/219)) ([9f02e3e](https://github.com/kc-workspace/kcws/commit/9f02e3e8c28d3f6353d10f9e0b067963e4ca5abd))
* **deps:** upgrade biome from 2.5.3 to 2.5.6 ([dc5e4ef](https://github.com/kc-workspace/kcws/commit/dc5e4efb2a521538f7bb27be922390a4ed67d53c))


### Bugfixes

* **kcconfigs/typedoc:** upgrade typedoc-github-theme peer to match with root ([63f6c91](https://github.com/kc-workspace/kcws/commit/63f6c9155007658607c6f4ad6c31dc6507f636a5))


### Documentation

* **kcconfigs/typedoc:** commit as is ([9c29194](https://github.com/kc-workspace/kcws/commit/9c29194c4f91b27a08bd867ab731785f71c8eed5))


### Code Refactoring

* change scripts from `:check` to `check:*` ([e904cd2](https://github.com/kc-workspace/kcws/commit/e904cd268f9935c784a9693b1ec12dd60f5e5fa3))
* use barrel import for plugins and remove empty defineConfig option ([9474fd0](https://github.com/kc-workspace/kcws/commit/9474fd0c9668bad18d259a49ac0c727f21112642))


### Miscellaneous Chores

* **deps-dev:** migrate to Vitest 5 ([#253](https://github.com/kc-workspace/kcws/issues/253)) ([d443847](https://github.com/kc-workspace/kcws/commit/d443847eb69177469110f0da19cb9ada8fad8f18))
* **kcconfigs/typedoc:** force update v0.3.0 =&gt; v0.4.4 ([a23f087](https://github.com/kc-workspace/kcws/commit/a23f087b7d5602bd1f2167c3a656f9b411b7f539))
* **kcconfigs/typedoc:** require Node 22 ([ed9dda1](https://github.com/kc-workspace/kcws/commit/ed9dda110f42064a59cf85cb7329ff07d12e5c32))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.0
    * @kcconfigs/tsconfig bumped to 2.1.3
    * @kcconfigs/tsdown bumped to 0.4.4
    * @kcconfigs/vitest bumped to 0.4.4

## [0.4.3](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.4.2...@kcconfigs/typedoc+v0.4.3) (2026-11-05)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 3.1.0
    * @kcconfigs/tsconfig bumped to 2.1.2
    * @kcconfigs/tsdown bumped to 0.4.3
    * @kcconfigs/vitest bumped to 0.4.3

## [0.4.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.4.1...@kcconfigs/typedoc+v0.4.2) (2026-11-05)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/tsconfig bumped to 2.1.1
    * @kcconfigs/tsdown bumped to 0.4.2
    * @kcconfigs/vitest bumped to 0.4.2

## [0.4.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.4.0...@kcconfigs/typedoc+v0.4.1) (2026-10-12)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/tsconfig bumped to 2.1.0
    * @kcconfigs/tsdown bumped to 0.4.1
    * @kcconfigs/vitest bumped to 0.4.1

## [0.4.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.3.8...@kcconfigs/typedoc+v0.4.0) (2026-10-11)


### ⚠ BREAKING CHANGES

* **deps-dev:** requires vitest ^5.0.0 (and vite as its peer dependency).
* **kcconfigs/typedoc:** Require Node.js 22 or newer.

### Bugfixes

* **kcconfigs/typedoc:** upgrade typedoc-github-theme peer to match with root ([63f6c91](https://github.com/kc-workspace/kcws/commit/63f6c9155007658607c6f4ad6c31dc6507f636a5))


### Miscellaneous Chores

* **deps-dev:** migrate to Vitest 5 ([#253](https://github.com/kc-workspace/kcws/issues/253)) ([d443847](https://github.com/kc-workspace/kcws/commit/d443847eb69177469110f0da19cb9ada8fad8f18))
* **kcconfigs/typedoc:** require Node 22 ([ed9dda1](https://github.com/kc-workspace/kcws/commit/ed9dda110f42064a59cf85cb7329ff07d12e5c32))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 3.0.0
    * @kcconfigs/tsconfig bumped to 2.0.0
    * @kcconfigs/tsdown bumped to 0.4.0
    * @kcconfigs/vitest bumped to 0.4.0

## [0.3.8](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.3.7...@kcconfigs/typedoc+v0.3.8) (2026-10-04)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/tsdown bumped to 0.3.1
    * @kcconfigs/vitest bumped to 0.3.5

## [0.3.7](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.3.6...@kcconfigs/typedoc+v0.3.7) (2026-09-18)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/tsdown bumped to 0.3.0
    * @kcconfigs/vitest bumped to 0.3.4

## [0.3.6](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.3.5...@kcconfigs/typedoc+v0.3.6) (2026-09-14)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.6
    * @kcconfigs/tsconfig bumped to 1.1.8
    * @kcconfigs/tsdown bumped to 0.2.11
    * @kcconfigs/vitest bumped to 0.3.3

## [0.3.5](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.3.4...@kcconfigs/typedoc+v0.3.5) (2026-09-14)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/tsconfig bumped to 1.1.7
    * @kcconfigs/tsdown bumped to 0.2.10
    * @kcconfigs/vitest bumped to 0.3.2

## [0.3.4](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.3.3...@kcconfigs/typedoc+v0.3.4) (2026-09-14)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.7 to 2.5.11 ([#227](https://github.com/kc-workspace/kcws/issues/227)) ([25dcfae](https://github.com/kc-workspace/kcws/commit/25dcfae79543746f01a39a2d8463643d2d662926))
* **deps:** bump the vitest group across 1 directory with 4 updates ([#219](https://github.com/kc-workspace/kcws/issues/219)) ([9f02e3e](https://github.com/kc-workspace/kcws/commit/9f02e3e8c28d3f6353d10f9e0b067963e4ca5abd))


### Documentation

* **kcconfigs/typedoc:** commit as is ([9c29194](https://github.com/kc-workspace/kcws/commit/9c29194c4f91b27a08bd867ab731785f71c8eed5))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.5
    * @kcconfigs/tsconfig bumped to 1.1.6
    * @kcconfigs/tsdown bumped to 0.2.9
    * @kcconfigs/vitest bumped to 0.3.1

## [0.3.3](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.3.2...@kcconfigs/typedoc+v0.3.3) (2026-08-25)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/tsconfig bumped to 1.1.5
    * @kcconfigs/tsdown bumped to 0.2.8
    * @kcconfigs/vitest bumped to 0.3.0

## [0.3.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.3.1...@kcconfigs/typedoc+v0.3.2) (2026-08-22)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.6 to 2.5.7 ([#205](https://github.com/kc-workspace/kcws/issues/205)) ([025fbd5](https://github.com/kc-workspace/kcws/commit/025fbd552f6166290dabbbc9a30fb91b5c819ffa))


### Code Refactoring

* change scripts from `:check` to `check:*` ([e904cd2](https://github.com/kc-workspace/kcws/commit/e904cd268f9935c784a9693b1ec12dd60f5e5fa3))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.4
    * @kcconfigs/tsconfig bumped to 1.1.4
    * @kcconfigs/tsdown bumped to 0.2.7
    * @kcconfigs/vitest bumped to 0.2.2

## [0.3.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.3.0...@kcconfigs/typedoc+v0.3.1) (2026-08-02)


### Performance Improvements

* **deps:** bump the vitest group across 1 directory with 3 updates ([#188](https://github.com/kc-workspace/kcws/issues/188)) ([9159e1b](https://github.com/kc-workspace/kcws/commit/9159e1b1b9e192ee93b1528a45b8d4f13b2c35bd))
* **deps:** upgrade biome from 2.5.3 to 2.5.6 ([dc5e4ef](https://github.com/kc-workspace/kcws/commit/dc5e4efb2a521538f7bb27be922390a4ed67d53c))


### Code Refactoring

* use barrel import for plugins and remove empty defineConfig option ([9474fd0](https://github.com/kc-workspace/kcws/commit/9474fd0c9668bad18d259a49ac0c727f21112642))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.3
    * @kcconfigs/tsconfig bumped to 1.1.3
    * @kcconfigs/tsdown bumped to 0.2.6
    * @kcconfigs/vitest bumped to 0.2.1

## [0.3.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.2.0-beta.7...@kcconfigs/typedoc+v0.3.0) (2026-07-28)


### Miscellaneous Chores

* **kcconfigs/typedoc:** force update v0.2.0-beta.7 =&gt; v0.3.0 ([e53b908](https://github.com/kc-workspace/kcws/commit/e53b908a8d1501df795dcd06fb58a5935106ca78))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.2
    * @kcconfigs/tsconfig bumped to 1.1.2
    * @kcconfigs/tsdown bumped to 0.2.5
    * @kcconfigs/vitest bumped to 0.2.0

## [0.2.0-beta.7](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.2.0-beta.6...@kcconfigs/typedoc+v0.2.0-beta.7) (2026-07-23)


### Performance Improvements

* **deps:** bump @biomejs/biome from 2.4.15 to 2.5.3 ([#171](https://github.com/kc-workspace/kcws/issues/171)) ([97638f0](https://github.com/kc-workspace/kcws/commit/97638f01c158a1a55c620edf1126480e314e783d))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.1
    * @kcconfigs/tsconfig bumped to 1.1.1
    * @kcconfigs/tsdown bumped to 0.2.4
    * @kcconfigs/vitest bumped to 0.1.2-beta.9

## [0.2.0-beta.6](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.2.0-beta.5...@kcconfigs/typedoc+v0.2.0-beta.6) (2026-07-23)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/tsconfig bumped to 1.1.0
    * @kcconfigs/tsdown bumped to 0.2.3
    * @kcconfigs/vitest bumped to 0.1.2-beta.8

## [0.2.0-beta.5](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.2.0-beta.4...@kcconfigs/typedoc+v0.2.0-beta.5) (2026-07-13)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/tsdown bumped to 0.2.2
    * @kcconfigs/vitest bumped to 0.1.2-beta.7

## [0.2.0-beta.4](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.1.2-beta.4...@kcconfigs/typedoc+v0.2.0-beta.4) (2026-07-13)


### ⚠ BREAKING CHANGES

* **kcconfigs/typedoc:** remove varvara-theme from typedoc as it not support typescript v6

### Features

* **kcconfigs/typedoc:** remove varvara-theme from typedoc as it not support typescript v6 ([9ed9814](https://github.com/kc-workspace/kcws/commit/9ed981444fd37d8a1c9412fa1ac4bd738a2325a3))


### Code Refactoring

* **kcconfigs/tsconfig:** relocate @kctypes/generic to tsconfig deps for TS 6 type resolution ([6a556ae](https://github.com/kc-workspace/kcws/commit/6a556aefb8872db0084fe43b5aa27e5f806f6d2b))
* **kcconfigs/typedoc:** migrate tsdown config to plugin-based ([618d5a2](https://github.com/kc-workspace/kcws/commit/618d5a26ba952935ed81832bc489248cf89deaaa))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.0
    * @kcconfigs/tsconfig bumped to 1.0.3
    * @kcconfigs/tsdown bumped to 0.2.1
    * @kcconfigs/vitest bumped to 0.1.2-beta.6

## [0.1.2-beta.4](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.1.2-beta.3...@kcconfigs/typedoc+v0.1.2-beta.4) (2026-07-06)


### Performance Improvements

* **deps:** bump @biomejs/biome from 2.4.10 to 2.4.15 ([#141](https://github.com/kc-workspace/kcws/issues/141)) ([dbbe17a](https://github.com/kc-workspace/kcws/commit/dbbe17a334f1ee2e43eb049ebeb0698c63e1d428))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.2
    * @kcconfigs/tsconfig bumped to 1.0.2
    * @kcconfigs/tsdown bumped to 0.2.0
    * @kcconfigs/vitest bumped to 0.1.2-beta.5

## [0.1.2-beta.3](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.1.2-beta.2...@kcconfigs/typedoc+v0.1.2-beta.3) (2026-06-02)


### Performance Improvements

* **deps:** bump tsdown from 0.20.3 to 0.22.0 ([#131](https://github.com/kc-workspace/kcws/issues/131)) ([d1782f8](https://github.com/kc-workspace/kcws/commit/d1782f850e1dd62ad1de4d52eba9ad322c946833))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.1
    * @kcconfigs/tsconfig bumped to 1.0.1
    * @kcconfigs/tsdown bumped to 0.1.2-beta.5
    * @kcconfigs/vitest bumped to 0.1.2-beta.4

## [0.1.2-beta.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.1.2-beta.1...@kcconfigs/typedoc+v0.1.2-beta.2) (2026-04-06)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.0
    * @kcconfigs/tsconfig bumped to 1.0.0
    * @kcconfigs/tsdown bumped to 0.1.2-beta.4
    * @kcconfigs/vitest bumped to 0.1.2-beta.3

## [0.1.2-beta.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.1.1-beta.1...@kcconfigs/typedoc+v0.1.2-beta.1) (2026-03-20)


### Documentation

* **kcconfigs/typedoc:** add README ([ffe852e](https://github.com/kc-workspace/kcws/commit/ffe852edd4ef1d181dc12844f959bdac8e31940e))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.0-beta.1
    * @kcconfigs/tsconfig bumped to 1.0.0-beta.1
    * @kcconfigs/tsdown bumped to 0.1.2-beta.3
    * @kcconfigs/vitest bumped to 0.1.2-beta.2
    * @kctypes/generic bumped to 1.30.4

## [0.1.1-beta.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.1.0-beta.1...@kcconfigs/typedoc+v0.1.1-beta.1) (2026-03-18)


### Performance Improvements

* **deps:** update biome schema version from 2.3.10 to 2.4.6 across all packages ([909ff7e](https://github.com/kc-workspace/kcws/commit/909ff7ede64869a571dac9969169067e8d4b7fbc))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 0.2.2
    * @kcconfigs/tsconfig bumped to 0.1.1
    * @kcconfigs/tsdown bumped to 0.1.1-beta.3
    * @kcconfigs/vitest bumped to 0.1.1-beta.2

## [0.1.0-beta.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/typedoc+v0.1.0-beta.0...@kcconfigs/typedoc+v0.1.0-beta.1) (2026-01-13)


### ⚠ BREAKING CHANGES

* **kcconfigs/tsconfig:** remove default types and kctypes, user must install themselves

### Features

* **kcconfigs/tsconfig:** remove default types and kctypes, user must install themselves ([5f2989d](https://github.com/kc-workspace/kcws/commit/5f2989d1c091a3ae78f43ce5320ff232246e035f))


### Bugfixes

* **script:** pnpm type:check should use tsc --noEmit instead of tsc --build ([e92504c](https://github.com/kc-workspace/kcws/commit/e92504ca6fca6bcfa2a863303000a5ba61d2dd40))


### Documentation

* add package version and changelog to documentation site ([722fab5](https://github.com/kc-workspace/kcws/commit/722fab5e2472b7d4e4fd5ba446c369f36bd1b4f1))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 0.2.1
    * @kcconfigs/tsconfig bumped to 0.1.0
    * @kcconfigs/tsdown bumped to 0.1.0-beta.3
    * @kcconfigs/vitest bumped to 0.1.0-beta.2

## 0.1.0-beta.0 (2026-01-10)


### ⚠ BREAKING CHANGES

* **kcconfigs/biome:** Use @kcconfigs/biome instead of @kcconfigs/biome/default when use shared config

### Features

* **kcconfigs/typedoc:** add new package for shared typedoc config ([3c7895f](https://github.com/kc-workspace/kcws/commit/3c7895fb06722361d7100356ff15fe91d458ddbc))
* **kcconfigs/typedoc:** new implementation using typescript instead of raw json ([902a3cb](https://github.com/kc-workspace/kcws/commit/902a3cb400894d53f3a1f7cf81733eb682035a08))
* **kcconfigs/typedoc:** update typedoc share config to use github theme instead ([11829ee](https://github.com/kc-workspace/kcws/commit/11829ee79f829819d54c26df431212d6f5851927))


### Performance Improvements

* **kcconfigs/biome:** remove /default exports and add typedoc conditions ([5e1ab7d](https://github.com/kc-workspace/kcws/commit/5e1ab7d9be478fedbb29d2e68801c7689cd39882))


### Bugfixes

* **kcconfigs/typedoc:** ignore test file from use as entrypoint ([83ff38a](https://github.com/kc-workspace/kcws/commit/83ff38ac6ae25ebd5d043adf9639d61b4cc72622))
* **kcconfigs/typedoc:** output didn't write to current directory ([0706ea8](https://github.com/kc-workspace/kcws/commit/0706ea878c9aa2b9a9f3ce331d093bb73f6b061a))
* trigger re-release please ([65447a7](https://github.com/kc-workspace/kcws/commit/65447a776ed2f8638f6f35a4d00277d407143114))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 0.2.0
    * @kcconfigs/tsconfig bumped to 0.1.0-beta.2
    * @kcconfigs/tsdown bumped to 0.1.0-beta.2
    * @kcconfigs/vitest bumped to 0.1.0-beta.1
