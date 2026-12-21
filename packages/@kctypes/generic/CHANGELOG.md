# Changelog

## [3.1.1](https://github.com/kc-workspace/kcws/compare/@kctypes/generic+v3.1.0...@kctypes/generic+v3.1.1) (2026-12-21)


### Performance Improvements

* **deps-dev:** bump vitest packages from 5.1.0 to 5.1.2 ([83b6216](https://github.com/kc-workspace/kcws/commit/83b6216f31a66fdf3c6483d0a6c2cc182bd7587b))
* **deps:** batch dependency upgrades and audit fixes ([5846ddd](https://github.com/kc-workspace/kcws/commit/5846ddddb73f63e88e8c499e5dd2999af5071367))

## [3.1.0](https://github.com/kc-workspace/kcws/compare/@kctypes/generic+v3.0.1...@kctypes/generic+v3.1.0) (2026-11-05)


### Features

* **kcconfigs/biome:** enable bracket spacing for objects ([#288](https://github.com/kc-workspace/kcws/issues/288)) ([f5769dc](https://github.com/kc-workspace/kcws/commit/f5769dcbc3d21f1589834e01a5bef32b44688c28))

## [3.0.1](https://github.com/kc-workspace/kcws/compare/@kctypes/generic+v3.0.0...@kctypes/generic+v3.0.1) (2026-11-05)


### Performance Improvements

* **deps-dev:** bump biome, vitest, tsdown and dev tooling ([b396c8c](https://github.com/kc-workspace/kcws/commit/b396c8c4d500142b6ee41d8d993f7a6aa9a0bdda))

## [3.0.0](https://github.com/kc-workspace/kcws/compare/@kctypes/generic+v2.0.1...@kctypes/generic+v3.0.0) (2026-10-11)


### ⚠ BREAKING CHANGES

* **deps-dev:** requires vitest ^5.0.0 (and vite as its peer dependency).
* **kctypes/generic:** Require Node.js 22 or newer.

### Miscellaneous Chores

* **deps-dev:** migrate to Vitest 5 ([#253](https://github.com/kc-workspace/kcws/issues/253)) ([d443847](https://github.com/kc-workspace/kcws/commit/d443847eb69177469110f0da19cb9ada8fad8f18))
* **kctypes/generic:** require Node 22 ([a04822a](https://github.com/kc-workspace/kcws/commit/a04822af37bfb23cc3a123543e8bf019cd88ac9f))

## [2.0.1](https://github.com/kc-workspace/kcws/compare/@kctypes/generic+v2.0.0...@kctypes/generic+v2.0.1) (2026-09-14)


### Performance Improvements

* **deps:** bump the vitest group across 1 directory with 4 updates ([#219](https://github.com/kc-workspace/kcws/issues/219)) ([9f02e3e](https://github.com/kc-workspace/kcws/commit/9f02e3e8c28d3f6353d10f9e0b067963e4ca5abd))

## [2.0.0](https://github.com/kc-workspace/kcws/compare/@kctypes/generic+v1.31.1...@kctypes/generic+v2.0.0) (2026-08-25)


### ⚠ BREAKING CHANGES

* **kctypes/generic:** export package as module type instead of cjs

### Performance Improvements

* **kctypes/generic:** export package as module type instead of cjs ([a7c0ad8](https://github.com/kc-workspace/kcws/commit/a7c0ad833b5a05b36f97f7f257e2c84e3140177b))

## [1.31.1](https://github.com/kc-workspace/kcws/compare/@kctypes/generic+v1.31.0...@kctypes/generic+v1.31.1) (2026-08-02)


### Performance Improvements

* **deps:** bump the vitest group across 1 directory with 3 updates ([#188](https://github.com/kc-workspace/kcws/issues/188)) ([9159e1b](https://github.com/kc-workspace/kcws/commit/9159e1b1b9e192ee93b1528a45b8d4f13b2c35bd))
* **kctypes/generic:** add AnyRecord for Record&lt;string, any&gt; ([1841b09](https://github.com/kc-workspace/kcws/commit/1841b09b9c028c2a3b2f1e156ea93bb3e1656e87))

## [1.31.0](https://github.com/kc-workspace/kcws/compare/@kctypes/generic+v1.30.4...@kctypes/generic+v1.31.0) (2026-07-23)


### Miscellaneous Chores

* **kctypes/generic:** force update v1.30.4 =&gt; v1.31.0 ([d7d1965](https://github.com/kc-workspace/kcws/commit/d7d1965e192a4dc87f058237ebb47a6e7df8ba8a))

## 1.30.4 (2026-03-20)


### Features

* **core:** move all packages into packages/* directory ([58230cd](https://github.com/kc-workspace/kcws/commit/58230cd286d0dea953d232806c91508ebfc57701))
* **kctypes/generic:** add DeepPartial utility type for deeply optional properties ([4b35aa3](https://github.com/kc-workspace/kcws/commit/4b35aa3c75d61c5e5847cb1e73de20b63f37f8d1))
* **kctypes/generic:** add new Constructor type ([a2c5ebe](https://github.com/kc-workspace/kcws/commit/a2c5ebeb4b6718e9e1c3b6be22e723a61e246328))


### Performance Improvements

* **deps:** use test:latest catalog instead of the default one ([e4307af](https://github.com/kc-workspace/kcws/commit/e4307af2f5981f975471a36e1ed507d276d4b2b1))
* **kctypes/generic:** no longer need to use bundler resolution and weird configuration ([a9adbdc](https://github.com/kc-workspace/kcws/commit/a9adbdc7b609edeba14aa7bdf3caf60eb61123ce))


### Bugfixes

* exclude node_modules from tsconfig to avoid parsing external dependency files ([2af05dc](https://github.com/kc-workspace/kcws/commit/2af05dcb910995551abf5141c153840710cea18f))
* homepage contains invalid url ([0ee37d6](https://github.com/kc-workspace/kcws/commit/0ee37d641fe5b04fb019099915c8aa3ddfed3be7))
* trigger re-release please ([65447a7](https://github.com/kc-workspace/kcws/commit/65447a776ed2f8638f6f35a4d00277d407143114))
* update typo from Typescript to TypeScript ([6720066](https://github.com/kc-workspace/kcws/commit/67200666353346343a67e350a471ec678d920dc5))


### Miscellaneous Chores

* **kctypes/generic:** force update v1.30.3 =&gt; v1.30.4 ([4cdff6f](https://github.com/kc-workspace/kcws/commit/4cdff6f82d58547eba6037d65dd42dc15e2111c0))
