# Changelog

## [0.6.4](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.6.3...@kcconfigs/commitlint+v0.6.4) (2026-12-21)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.6.5 to 2.6.7 ([#308](https://github.com/kc-workspace/kcws/issues/308)) ([d87c60f](https://github.com/kc-workspace/kcws/commit/d87c60fff9bbdc54d9ba5fa3090c96dd3f4ce567))
* **deps-dev:** bump @biomejs/biome from 2.6.7 to 2.6.11 ([035863f](https://github.com/kc-workspace/kcws/commit/035863fe70598440cb971c0379d8798fc7d6594e))
* **deps-dev:** bump commitlint packages from 21.2.x to 21.3.0 ([4d88ec4](https://github.com/kc-workspace/kcws/commit/4d88ec41de0a1c63f1e95520a39d7eede3bc8f70))
* **deps-dev:** bump vitest packages from 5.1.0 to 5.1.2 ([83b6216](https://github.com/kc-workspace/kcws/commit/83b6216f31a66fdf3c6483d0a6c2cc182bd7587b))
* **deps:** batch dependency upgrades and audit fixes ([5846ddd](https://github.com/kc-workspace/kcws/commit/5846ddddb73f63e88e8c499e5dd2999af5071367))
* **deps:** bump tsdown and @tsdown/css from 0.23.5 to 0.23.11 ([85b3c22](https://github.com/kc-workspace/kcws/commit/85b3c228285ffce72bb0a0c78f7f781c4aa56c0b))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kcinternals/config-builder bumped to 0.3.7
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.3
    * @kcconfigs/tsconfig bumped to 2.1.6
    * @kcconfigs/tsdown bumped to 0.4.7
    * @kcconfigs/vitest bumped to 0.4.7

## [0.6.3](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.6.2...@kcconfigs/commitlint+v0.6.3) (2026-11-06)


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kcinternals/config-builder bumped to 0.3.6
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.2
    * @kcconfigs/tsconfig bumped to 2.1.5
    * @kcconfigs/tsdown bumped to 0.4.6
    * @kcconfigs/vitest bumped to 0.4.6

## [0.6.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.6.1...@kcconfigs/commitlint+v0.6.2) (2026-11-05)


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kcinternals/config-builder bumped to 0.3.5
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.1
    * @kcconfigs/tsconfig bumped to 2.1.4
    * @kcconfigs/tsdown bumped to 0.4.5
    * @kcconfigs/vitest bumped to 0.4.5

## [0.6.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.6.0...@kcconfigs/commitlint+v0.6.1) (2026-11-05)


### Features

* **kcconfigs/biome:** enable bracket spacing for objects ([#288](https://github.com/kc-workspace/kcws/issues/288)) ([f5769dc](https://github.com/kc-workspace/kcws/commit/f5769dcbc3d21f1589834e01a5bef32b44688c28))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kcinternals/config-builder bumped to 0.3.4
  * devDependencies
    * @kcconfigs/biome bumped to 4.2.0
    * @kcconfigs/tsconfig bumped to 2.1.3
    * @kcconfigs/tsdown bumped to 0.4.4
    * @kcconfigs/vitest bumped to 0.4.4

## [0.6.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.4.3...@kcconfigs/commitlint+v0.6.0) (2026-11-05)


### ⚠ BREAKING CHANGES

* **kcconfigs/biome:** requires Biome 2.6.0 or newer. Extend presets as @kcconfigs/biome/configs/<name> instead of @kcconfigs/biome or @kcconfigs/biome/<name>.
* **deps-dev:** requires vitest ^5.0.0 (and vite as its peer dependency).
* **kcconfigs/commitlint:** defineConfig no longer accepts { types, autoScopes, scopes }. Use typesPlugin(mode), scopePlugin(scopes) or autoScopePlugin(additional) from @kcconfigs/commitlint/plugins instead.

### Features

* **kcconfigs/biome:** publish presets through a Biome manifest ([56d882b](https://github.com/kc-workspace/kcws/commit/56d882bc43e081ec9dc8c4b341ae870d16337765))
* **kcconfigs/commitlint:** migrate to @kcinternals/config-builder plugin API ([96e4213](https://github.com/kc-workspace/kcws/commit/96e42134892610b091e40a598549b4685266ff0f))


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.15 to 2.6.2 ([169a69d](https://github.com/kc-workspace/kcws/commit/169a69df4a9259db4bb83b9b15c3d02d57f987ad))
* **deps-dev:** bump @biomejs/biome from 2.5.6 to 2.5.7 ([#205](https://github.com/kc-workspace/kcws/issues/205)) ([025fbd5](https://github.com/kc-workspace/kcws/commit/025fbd552f6166290dabbbc9a30fb91b5c819ffa))
* **deps-dev:** bump @biomejs/biome from 2.5.7 to 2.5.11 ([#227](https://github.com/kc-workspace/kcws/issues/227)) ([25dcfae](https://github.com/kc-workspace/kcws/commit/25dcfae79543746f01a39a2d8463643d2d662926))
* **deps-dev:** bump biome, vitest, tsdown and dev tooling ([b396c8c](https://github.com/kc-workspace/kcws/commit/b396c8c4d500142b6ee41d8d993f7a6aa9a0bdda))
* **deps-dev:** bump the commitlint group across 1 directory with 3 updates ([#215](https://github.com/kc-workspace/kcws/issues/215)) ([76f6943](https://github.com/kc-workspace/kcws/commit/76f6943767aad9c8a479c2ccc8ebc9359dd58419))
* **deps:** bump @biomejs/biome from 2.4.15 to 2.5.3 ([#171](https://github.com/kc-workspace/kcws/issues/171)) ([97638f0](https://github.com/kc-workspace/kcws/commit/97638f01c158a1a55c620edf1126480e314e783d))
* **deps:** bump the commitlint group across 1 directory with 4 updates ([#168](https://github.com/kc-workspace/kcws/issues/168)) ([68ce0be](https://github.com/kc-workspace/kcws/commit/68ce0be74f6d1d450b52dade886d04ff3885c6c8))
* **deps:** bump the commitlint group across 1 directory with 5 updates ([#159](https://github.com/kc-workspace/kcws/issues/159)) ([456e4e0](https://github.com/kc-workspace/kcws/commit/456e4e0937dcfb22f6263a2bc9efd7b5a4863e03))
* **deps:** bump the vitest group across 1 directory with 3 updates ([#188](https://github.com/kc-workspace/kcws/issues/188)) ([9159e1b](https://github.com/kc-workspace/kcws/commit/9159e1b1b9e192ee93b1528a45b8d4f13b2c35bd))
* **deps:** bump the vitest group across 1 directory with 4 updates ([#219](https://github.com/kc-workspace/kcws/issues/219)) ([9f02e3e](https://github.com/kc-workspace/kcws/commit/9f02e3e8c28d3f6353d10f9e0b067963e4ca5abd))
* **deps:** upgrade biome from 2.5.3 to 2.5.6 ([dc5e4ef](https://github.com/kc-workspace/kcws/commit/dc5e4efb2a521538f7bb27be922390a4ed67d53c))
* **kcconfigs/commitlint:** migrate tsdown config to new apis ([dd891b1](https://github.com/kc-workspace/kcws/commit/dd891b1943a12c7942c42391ce7adbd15cff2613))


### Documentation

* **kcconfigs/commitlint:** init readme ([c61646e](https://github.com/kc-workspace/kcws/commit/c61646e3c3bd53e393435da1c7773dda6e81c122))
* **kcconfigs/commitlint:** split async config section and align plugin table ([3a69502](https://github.com/kc-workspace/kcws/commit/3a69502bdee65efd5b7047a12e27d23cc3fef867))


### Code Refactoring

* change scripts from `:check` to `check:*` ([e904cd2](https://github.com/kc-workspace/kcws/commit/e904cd268f9935c784a9693b1ec12dd60f5e5fa3))
* **kcconfigs/commitlint:** migrate to async config-builder APIs ([5f8d350](https://github.com/kc-workspace/kcws/commit/5f8d3503d5bbc956af8ef6a6e5ff8a3cef4ab635))
* **kcconfigs/commitlint:** re-export Severity directly ([47368c5](https://github.com/kc-workspace/kcws/commit/47368c534df4113e1f108fafddb1d89dc6c35baf))
* **kcconfigs/commitlint:** use number type for plugin priority constants ([a70843d](https://github.com/kc-workspace/kcws/commit/a70843dbc5290529b79038b6bbf1031c4d5a8369))
* **kcconfigs/commitlint:** wrap plugin inputs with Promise.resolve ([2bff15a](https://github.com/kc-workspace/kcws/commit/2bff15a98a80c9a6d85ed92c5db3f4a2af2b0b9e))


### Miscellaneous Chores

* **deps-dev:** migrate to Vitest 5 ([#253](https://github.com/kc-workspace/kcws/issues/253)) ([d443847](https://github.com/kc-workspace/kcws/commit/d443847eb69177469110f0da19cb9ada8fad8f18))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kcinternals/config-builder bumped to 0.5.0
  * devDependencies
    * @kcconfigs/biome bumped to 4.1.0
    * @kcconfigs/tsconfig bumped to 3.0.1
    * @kcconfigs/tsdown bumped to 0.6.0
    * @kcconfigs/vitest bumped to 0.2.0

## [0.4.3](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.4.2...@kcconfigs/commitlint+v0.4.3) (2026-11-05)


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kcinternals/config-builder bumped to 0.3.3
  * devDependencies
    * @kcconfigs/biome bumped to 3.1.0
    * @kcconfigs/tsconfig bumped to 2.1.2
    * @kcconfigs/tsdown bumped to 0.4.3
    * @kcconfigs/vitest bumped to 0.4.3

## [0.4.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.4.1...@kcconfigs/commitlint+v0.4.2) (2026-11-05)


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kcinternals/config-builder bumped to 0.3.2
  * devDependencies
    * @kcconfigs/tsconfig bumped to 2.1.1
    * @kcconfigs/tsdown bumped to 0.4.2
    * @kcconfigs/vitest bumped to 0.4.2

## [0.4.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.4.0...@kcconfigs/commitlint+v0.4.1) (2026-10-12)


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kcinternals/config-builder bumped to 0.3.1
  * devDependencies
    * @kcconfigs/tsconfig bumped to 2.1.0
    * @kcconfigs/tsdown bumped to 0.4.1
    * @kcconfigs/vitest bumped to 0.4.1

## [0.4.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.3.1...@kcconfigs/commitlint+v0.4.0) (2026-10-11)


### ⚠ BREAKING CHANGES

* **deps-dev:** requires vitest ^5.0.0 (and vite as its peer dependency).

### Code Refactoring

* **kcconfigs/commitlint:** migrate to async config-builder APIs ([5f8d350](https://github.com/kc-workspace/kcws/commit/5f8d3503d5bbc956af8ef6a6e5ff8a3cef4ab635))


### Miscellaneous Chores

* **deps-dev:** migrate to Vitest 5 ([#253](https://github.com/kc-workspace/kcws/issues/253)) ([d443847](https://github.com/kc-workspace/kcws/commit/d443847eb69177469110f0da19cb9ada8fad8f18))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kcinternals/config-builder bumped to 0.3.0
  * devDependencies
    * @kcconfigs/biome bumped to 3.0.0
    * @kcconfigs/tsconfig bumped to 2.0.0
    * @kcconfigs/tsdown bumped to 0.4.0
    * @kcconfigs/vitest bumped to 0.4.0

## [0.3.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.3.0...@kcconfigs/commitlint+v0.3.1) (2026-10-04)


### Code Refactoring

* **kcconfigs/commitlint:** re-export Severity directly ([47368c5](https://github.com/kc-workspace/kcws/commit/47368c534df4113e1f108fafddb1d89dc6c35baf))
* **kcconfigs/commitlint:** use number type for plugin priority constants ([a70843d](https://github.com/kc-workspace/kcws/commit/a70843dbc5290529b79038b6bbf1031c4d5a8369))
* **kcconfigs/commitlint:** wrap plugin inputs with Promise.resolve ([2bff15a](https://github.com/kc-workspace/kcws/commit/2bff15a98a80c9a6d85ed92c5db3f4a2af2b0b9e))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @kcinternals/config-builder bumped to 0.2.6
  * devDependencies
    * @kcconfigs/tsdown bumped to 0.3.1
    * @kcconfigs/vitest bumped to 0.3.5

## [0.3.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.15...@kcconfigs/commitlint+v0.3.0) (2026-09-18)


### ⚠ BREAKING CHANGES

* **kcconfigs/commitlint:** defineConfig no longer accepts { types, autoScopes, scopes }. Use typesPlugin(mode), scopePlugin(scopes) or autoScopePlugin(additional) from @kcconfigs/commitlint/plugins instead.

### Features

* **kcconfigs/commitlint:** migrate to @kcinternals/config-builder plugin API ([96e4213](https://github.com/kc-workspace/kcws/commit/96e42134892610b091e40a598549b4685266ff0f))


### Documentation

* **kcconfigs/commitlint:** split async config section and align plugin table ([3a69502](https://github.com/kc-workspace/kcws/commit/3a69502bdee65efd5b7047a12e27d23cc3fef867))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/tsdown bumped to 0.3.0
    * @kcconfigs/vitest bumped to 0.3.4

## [0.2.15](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.14...@kcconfigs/commitlint+v0.2.15) (2026-09-14)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.6
    * @kcconfigs/tsconfig bumped to 1.1.8
    * @kcconfigs/tsdown bumped to 0.2.11
    * @kcconfigs/vitest bumped to 0.3.3

## [0.2.14](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.13...@kcconfigs/commitlint+v0.2.14) (2026-09-14)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/tsconfig bumped to 1.1.7
    * @kcconfigs/tsdown bumped to 0.2.10
    * @kcconfigs/vitest bumped to 0.3.2

## [0.2.13](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.12...@kcconfigs/commitlint+v0.2.13) (2026-09-14)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.7 to 2.5.11 ([#227](https://github.com/kc-workspace/kcws/issues/227)) ([25dcfae](https://github.com/kc-workspace/kcws/commit/25dcfae79543746f01a39a2d8463643d2d662926))
* **deps-dev:** bump the commitlint group across 1 directory with 3 updates ([#215](https://github.com/kc-workspace/kcws/issues/215)) ([76f6943](https://github.com/kc-workspace/kcws/commit/76f6943767aad9c8a479c2ccc8ebc9359dd58419))
* **deps:** bump the vitest group across 1 directory with 4 updates ([#219](https://github.com/kc-workspace/kcws/issues/219)) ([9f02e3e](https://github.com/kc-workspace/kcws/commit/9f02e3e8c28d3f6353d10f9e0b067963e4ca5abd))


### Documentation

* **kcconfigs/commitlint:** init readme ([c61646e](https://github.com/kc-workspace/kcws/commit/c61646e3c3bd53e393435da1c7773dda6e81c122))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.5
    * @kcconfigs/tsconfig bumped to 1.1.6
    * @kcconfigs/tsdown bumped to 0.2.9
    * @kcconfigs/vitest bumped to 0.3.1

## [0.2.12](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.11...@kcconfigs/commitlint+v0.2.12) (2026-08-25)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/tsconfig bumped to 1.1.5
    * @kcconfigs/tsdown bumped to 0.2.8
    * @kcconfigs/vitest bumped to 0.3.0

## [0.2.11](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.10...@kcconfigs/commitlint+v0.2.11) (2026-08-22)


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

## [0.2.10](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.9...@kcconfigs/commitlint+v0.2.10) (2026-08-02)


### Performance Improvements

* **deps:** bump the vitest group across 1 directory with 3 updates ([#188](https://github.com/kc-workspace/kcws/issues/188)) ([9159e1b](https://github.com/kc-workspace/kcws/commit/9159e1b1b9e192ee93b1528a45b8d4f13b2c35bd))
* **deps:** upgrade biome from 2.5.3 to 2.5.6 ([dc5e4ef](https://github.com/kc-workspace/kcws/commit/dc5e4efb2a521538f7bb27be922390a4ed67d53c))
* **kcconfigs/commitlint:** migrate tsdown config to new apis ([dd891b1](https://github.com/kc-workspace/kcws/commit/dd891b1943a12c7942c42391ce7adbd15cff2613))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.3
    * @kcconfigs/tsconfig bumped to 1.1.3
    * @kcconfigs/tsdown bumped to 0.2.6
    * @kcconfigs/vitest bumped to 0.2.1

## [0.2.9](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.8...@kcconfigs/commitlint+v0.2.9) (2026-07-28)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.2
    * @kcconfigs/tsconfig bumped to 1.1.2
    * @kcconfigs/tsdown bumped to 0.2.5
    * @kcconfigs/vitest bumped to 0.2.0

## [0.2.8](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.7...@kcconfigs/commitlint+v0.2.8) (2026-07-23)


### Performance Improvements

* **deps:** bump @biomejs/biome from 2.4.15 to 2.5.3 ([#171](https://github.com/kc-workspace/kcws/issues/171)) ([97638f0](https://github.com/kc-workspace/kcws/commit/97638f01c158a1a55c620edf1126480e314e783d))
* **deps:** bump the commitlint group across 1 directory with 4 updates ([#168](https://github.com/kc-workspace/kcws/issues/168)) ([68ce0be](https://github.com/kc-workspace/kcws/commit/68ce0be74f6d1d450b52dade886d04ff3885c6c8))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.1
    * @kcconfigs/tsconfig bumped to 1.1.1
    * @kcconfigs/tsdown bumped to 0.2.4
    * @kcconfigs/vitest bumped to 0.1.2-beta.9

## [0.2.7](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.6...@kcconfigs/commitlint+v0.2.7) (2026-07-23)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/tsconfig bumped to 1.1.0
    * @kcconfigs/tsdown bumped to 0.2.3
    * @kcconfigs/vitest bumped to 0.1.2-beta.8

## [0.2.6](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.5...@kcconfigs/commitlint+v0.2.6) (2026-07-13)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/tsdown bumped to 0.2.2
    * @kcconfigs/vitest bumped to 0.1.2-beta.7

## [0.2.5](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.4...@kcconfigs/commitlint+v0.2.5) (2026-07-13)


### Performance Improvements

* **deps:** bump the commitlint group across 1 directory with 5 updates ([#159](https://github.com/kc-workspace/kcws/issues/159)) ([456e4e0](https://github.com/kc-workspace/kcws/commit/456e4e0937dcfb22f6263a2bc9efd7b5a4863e03))


### Code Refactoring

* **kcconfigs/commitlint:** migrate tsdown config to plugin-based ([745a2a8](https://github.com/kc-workspace/kcws/commit/745a2a880cfe25187e62e0dbe0e9aae517fb6146))
* **kcconfigs/tsconfig:** relocate @kctypes/generic to tsconfig deps for TS 6 type resolution ([6a556ae](https://github.com/kc-workspace/kcws/commit/6a556aefb8872db0084fe43b5aa27e5f806f6d2b))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 2.0.0
    * @kcconfigs/tsconfig bumped to 1.0.3
    * @kcconfigs/tsdown bumped to 0.2.1
    * @kcconfigs/vitest bumped to 0.1.2-beta.6

## [0.2.4](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.3...@kcconfigs/commitlint+v0.2.4) (2026-07-06)


### Performance Improvements

* **deps:** bump @biomejs/biome from 2.4.10 to 2.4.15 ([#141](https://github.com/kc-workspace/kcws/issues/141)) ([dbbe17a](https://github.com/kc-workspace/kcws/commit/dbbe17a334f1ee2e43eb049ebeb0698c63e1d428))
* **deps:** bump yaml from 2.8.3 to 2.9.0 ([#143](https://github.com/kc-workspace/kcws/issues/143)) ([70b3b36](https://github.com/kc-workspace/kcws/commit/70b3b3623defdaf74e5e12418c20f2f34c177d19))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.2
    * @kcconfigs/tsconfig bumped to 1.0.2
    * @kcconfigs/tsdown bumped to 0.2.0
    * @kcconfigs/vitest bumped to 0.1.2-beta.5

## [0.2.3](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.2...@kcconfigs/commitlint+v0.2.3) (2026-06-02)


### Performance Improvements

* **deps:** bump @pnpm/workspace.find-packages ([612aec1](https://github.com/kc-workspace/kcws/commit/612aec1a3e9ccc89111a2fae58a404d8ead66de0))
* **deps:** bump @pnpm/workspace.find-packages from 1000.0.64 to 1000.0.65 ([#105](https://github.com/kc-workspace/kcws/issues/105)) ([612aec1](https://github.com/kc-workspace/kcws/commit/612aec1a3e9ccc89111a2fae58a404d8ead66de0))
* **deps:** bump tsdown from 0.20.3 to 0.22.0 ([#131](https://github.com/kc-workspace/kcws/issues/131)) ([d1782f8](https://github.com/kc-workspace/kcws/commit/d1782f850e1dd62ad1de4d52eba9ad322c946833))


### Bugfixes

* update lint error ([40af0d8](https://github.com/kc-workspace/kcws/commit/40af0d886db352e14270c8fb308b877d53769449))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.1
    * @kcconfigs/tsconfig bumped to 1.0.1
    * @kcconfigs/tsdown bumped to 0.1.2-beta.5
    * @kcconfigs/vitest bumped to 0.1.2-beta.4

## [0.2.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.1...@kcconfigs/commitlint+v0.2.2) (2026-04-06)


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.0
    * @kcconfigs/tsconfig bumped to 1.0.0
    * @kcconfigs/tsdown bumped to 0.1.2-beta.4
    * @kcconfigs/vitest bumped to 0.1.2-beta.3

## [0.2.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.2.0...@kcconfigs/commitlint+v0.2.1) (2026-04-05)


### Performance Improvements

* **deps:** bump @pnpm/workspace.find-packages ([742ed61](https://github.com/kc-workspace/kcws/commit/742ed615d8f32d067173e185f79b3766b575e2e5))
* **deps:** bump @pnpm/workspace.find-packages from 1000.0.52 to 1000.0.64 ([#93](https://github.com/kc-workspace/kcws/issues/93)) ([742ed61](https://github.com/kc-workspace/kcws/commit/742ed615d8f32d067173e185f79b3766b575e2e5))

## [0.2.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.1.1-beta.2...@kcconfigs/commitlint+v0.2.0) (2026-03-20)


### Miscellaneous Chores

* **kcconfigs/commitlint:** force update v0.1.1-beta.2 =&gt; v0.2.0 ([02ca4c7](https://github.com/kc-workspace/kcws/commit/02ca4c7a2b1a7de3aae5968d8af12fb61638b8c7))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 1.0.0-beta.1
    * @kcconfigs/tsconfig bumped to 1.0.0-beta.1
    * @kcconfigs/tsdown bumped to 0.1.2-beta.3
    * @kcconfigs/vitest bumped to 0.1.2-beta.2
    * @kctypes/generic bumped to 1.30.4

## [0.1.1-beta.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.1.0-beta.2...@kcconfigs/commitlint+v0.1.1-beta.2) (2026-03-18)


### Features

* **kcconfigs/commitlint:** set inlineOnly to bundle shared config instead of externalize ([3890ecc](https://github.com/kc-workspace/kcws/commit/3890ecc9bf3f094f1e6ab710ee5e23d525a6372b))


### Performance Improvements

* **deps:** bump tsdown from 0.18.4 to 0.20.1 ([#70](https://github.com/kc-workspace/kcws/issues/70)) ([24a3e06](https://github.com/kc-workspace/kcws/commit/24a3e0689e5b512d7a80fb6719387ab777662bb7))
* **deps:** update biome schema version from 2.3.10 to 2.4.6 across all packages ([909ff7e](https://github.com/kc-workspace/kcws/commit/909ff7ede64869a571dac9969169067e8d4b7fbc))


### Code Refactoring

* **kcconfigs/commitlint:** simplify import of baseConfig and destructure properties ([b00ec83](https://github.com/kc-workspace/kcws/commit/b00ec8309684080b2f59c78a5b0f6da60d948b7e))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 0.2.2
    * @kcconfigs/tsconfig bumped to 0.1.1
    * @kcconfigs/tsdown bumped to 0.1.1-beta.3
    * @kcconfigs/vitest bumped to 0.1.1-beta.2

## [0.1.0-beta.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.1.0-beta.1...@kcconfigs/commitlint+v0.1.0-beta.2) (2026-01-13)


### ⚠ BREAKING CHANGES

* **kcconfigs/tsconfig:** remove default types and kctypes, user must install themselves

### Features

* **kcconfigs/tsconfig:** remove default types and kctypes, user must install themselves ([5f2989d](https://github.com/kc-workspace/kcws/commit/5f2989d1c091a3ae78f43ce5320ff232246e035f))


### Performance Improvements

* **deps:** bump @pnpm/workspace.find-packages ([6ee1db9](https://github.com/kc-workspace/kcws/commit/6ee1db95072cc91366712206ddf4c54fb764ccb6))
* **deps:** bump @pnpm/workspace.find-packages from 1000.0.49 to 1000.0.52 ([#54](https://github.com/kc-workspace/kcws/issues/54)) ([6ee1db9](https://github.com/kc-workspace/kcws/commit/6ee1db95072cc91366712206ddf4c54fb764ccb6))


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

## [0.1.0-beta.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/commitlint+v0.1.0-beta.0...@kcconfigs/commitlint+v0.1.0-beta.1) (2026-01-10)


### ⚠ BREAKING CHANGES

* **kcconfigs/biome:** Use @kcconfigs/biome instead of @kcconfigs/biome/default when use shared config

### Features

* **config:** use shared typedoc config instead of manually config on every packages ([fd4cdc6](https://github.com/kc-workspace/kcws/commit/fd4cdc607f0fde49e5863c77aa7e0627676d0c42))


### Performance Improvements

* **config:** remove typedoc on package level, only use root level ([b24e48f](https://github.com/kc-workspace/kcws/commit/b24e48f5c03ee8e095dc795f3b7643d5adce406a))
* **kcconfigs/biome:** remove /default exports and add typedoc conditions ([5e1ab7d](https://github.com/kc-workspace/kcws/commit/5e1ab7d9be478fedbb29d2e68801c7689cd39882))


### Bugfixes

* **config:** update schema version from 2.3.8 to 2.3.10 across all biome configuration files ([751ee20](https://github.com/kc-workspace/kcws/commit/751ee207527ed05720ad415927e0b0f27bdf9bdf))


### Documentation

* update changelog to fix invalid url ([7f14bb5](https://github.com/kc-workspace/kcws/commit/7f14bb520342dc1dfb546a166bf64ef8a357451e))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 0.2.0
    * @kcconfigs/tsconfig bumped to 0.1.0-beta.2
    * @kcconfigs/tsdown bumped to 0.1.0-beta.2
    * @kcconfigs/vitest bumped to 0.1.0-beta.1

## 0.1.0-beta.0 (2025-12-28)


### Features

* **kcconfigs/commitlint:** add minimal type mode to only include 4 types ([181a731](https://github.com/kc-workspace/kcws/commit/181a7316219330d4107b29e29a11b6878fc3e32e))
* **kcconfigs/commitlint:** add new package for commitlint config ([1ce04a2](https://github.com/kc-workspace/kcws/commit/1ce04a206c2a12b930213e8b9e129e7b2874562a))
* **kcconfigs/commitlint:** add vitest configuration and implement tests for apis ([6f01788](https://github.com/kc-workspace/kcws/commit/6f0178871ca2d7545b5585890765e48a97a4586b))


### Performance Improvements

* improve pnpm script and dependencies catalogs ([672ccc2](https://github.com/kc-workspace/kcws/commit/672ccc2bf6a14421bd0582bded85c86c7db70c82))
* **kcconfigs/commitlint:** remove custom commit type, and use standard instead ([f02c53a](https://github.com/kc-workspace/kcws/commit/f02c53a7a5b757fa70dfbd33010e94d063349ac0))
* **kcconfigs/commitlint:** use generic global types instead of union ourself ([8082837](https://github.com/kc-workspace/kcws/commit/808283791de3f291a0bac3cbc8c7a948c465e9da))


### Bugfixes

* homepage contains invalid url ([0ee37d6](https://github.com/kc-workspace/kcws/commit/0ee37d641fe5b04fb019099915c8aa3ddfed3be7))
* **kcconfigs/commitlint:** remove unused dependencies from package.json file ([3d627ee](https://github.com/kc-workspace/kcws/commit/3d627eef7b9d48da3f080a89dc796b23da2d7140))
* trigger re-release please ([65447a7](https://github.com/kc-workspace/kcws/commit/65447a776ed2f8638f6f35a4d00277d407143114))
* update all `@kcconfigs` description so it trigger new deployment with new tag separator ([cf5be8c](https://github.com/kc-workspace/kcws/commit/cf5be8cc02fba8becb7e8f31fd6f3a741c0f0b95))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @kcconfigs/biome bumped to 0.1.1
    * @kcconfigs/tsconfig bumped to 0.1.0-beta.1
    * @kcconfigs/tsdown bumped to 0.1.0-beta.1
    * @kcconfigs/vitest bumped to 0.1.0-beta.0
