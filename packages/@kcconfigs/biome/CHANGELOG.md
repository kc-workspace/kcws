# Changelog

## [4.2.3](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v4.2.2...@kcconfigs/biome+v4.2.3) (2026-12-21)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.6.5 to 2.6.7 ([#308](https://github.com/kc-workspace/kcws/issues/308)) ([d87c60f](https://github.com/kc-workspace/kcws/commit/d87c60fff9bbdc54d9ba5fa3090c96dd3f4ce567))
* **deps-dev:** bump @biomejs/biome from 2.6.7 to 2.6.11 ([035863f](https://github.com/kc-workspace/kcws/commit/035863fe70598440cb971c0379d8798fc7d6594e))
* **deps:** batch dependency upgrades and audit fixes ([5846ddd](https://github.com/kc-workspace/kcws/commit/5846ddddb73f63e88e8c499e5dd2999af5071367))

## [4.2.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v4.2.1...@kcconfigs/biome+v4.2.2) (2026-11-06)


### Bugfixes

* **kcconfigs/biome:** indent script and style in htmlFull formatter ([#291](https://github.com/kc-workspace/kcws/issues/291)) ([40261ba](https://github.com/kc-workspace/kcws/commit/40261baac80da8e2b64a62ac339943886deb1f7c))

## [4.2.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v4.2.0...@kcconfigs/biome+v4.2.1) (2026-11-05)


### Bugfixes

* **kcconfigs/biome:** enable html formatter in htmlFull feature ([#289](https://github.com/kc-workspace/kcws/issues/289)) ([d5ba5d3](https://github.com/kc-workspace/kcws/commit/d5ba5d321a9c3e0257fda87329664939a80d8d72))

## [4.2.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v4.1.0...@kcconfigs/biome+v4.2.0) (2026-11-05)


### Features

* **kcconfigs/biome:** enable bracket spacing for objects ([#288](https://github.com/kc-workspace/kcws/issues/288)) ([f5769dc](https://github.com/kc-workspace/kcws/commit/f5769dcbc3d21f1589834e01a5bef32b44688c28))

## [4.1.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v4.0.0...@kcconfigs/biome+v4.1.0) (2026-11-05)


### Features

* **kcconfigs/biome:** indent markdown with spaces ([06fde9a](https://github.com/kc-workspace/kcws/commit/06fde9acdd7bb7917fed94896639b6580fe6ba89))


### Performance Improvements

* **deps-dev:** bump biome, vitest, tsdown and dev tooling ([b396c8c](https://github.com/kc-workspace/kcws/commit/b396c8c4d500142b6ee41d8d993f7a6aa9a0bdda))

## [4.0.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v3.1.0...@kcconfigs/biome+v4.0.0) (2026-11-05)


### ⚠ BREAKING CHANGES

* **kcconfigs/biome:** requires Biome 2.6.0 or newer. Extend presets as @kcconfigs/biome/configs/<name> instead of @kcconfigs/biome or @kcconfigs/biome/<name>.

### Features

* **kcconfigs/biome:** always expand package.json in base preset ([1e2b9d7](https://github.com/kc-workspace/kcws/commit/1e2b9d77566ff992431ab1823131f9b2568ded4f))
* **kcconfigs/biome:** publish presets through a Biome manifest ([56d882b](https://github.com/kc-workspace/kcws/commit/56d882bc43e081ec9dc8c4b341ae870d16337765))


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.15 to 2.6.2 ([169a69d](https://github.com/kc-workspace/kcws/commit/169a69df4a9259db4bb83b9b15c3d02d57f987ad))

## [3.1.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v3.0.0...@kcconfigs/biome+v3.1.0) (2026-11-05)


### ⚠ BREAKING CHANGES

* **kcconfigs/biome:** the svelte preset no longer disables useConst, useImportType, noUnusedVariables, and noUnusedImports for *.svelte files, and no longer sets formatter.useEditorconfig.

### Features

* **kcconfigs/biome:** add astro preset ([f322bdf](https://github.com/kc-workspace/kcws/commit/f322bdf95de9952f9896434fc9afca73df92a10b))
* **kcconfigs/biome:** enable full svelte support in svelte preset ([8124f6a](https://github.com/kc-workspace/kcws/commit/8124f6ac13e50eb95e42d153e56fa2d0430705aa))
* **kcconfigs/biome:** set explicit formatter options in base preset ([159b21c](https://github.com/kc-workspace/kcws/commit/159b21c32fe3b3645270600008d114aa11fcc41f))
* **kcconfigs/biome:** trim file excludes in presets ([ad63944](https://github.com/kc-workspace/kcws/commit/ad63944f78e9ab816c16c645615fb69ca42cf1b5))


### Bugfixes

* **kcconfigs/biome:** exclude node_modules in default preset ([8dd00f9](https://github.com/kc-workspace/kcws/commit/8dd00f97abcb1749ea023e6e82abdf2a071e7a4c))


### Miscellaneous Chores

* **kcconfigs/biome:** force update v3.0.0 =&gt; v3.1.0 ([11e23bc](https://github.com/kc-workspace/kcws/commit/11e23bc932125c888f6261489f40f2b650d546cb))

## [3.0.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v2.0.6...@kcconfigs/biome+v3.0.0) (2026-10-11)


### ⚠ BREAKING CHANGES

* **deps-dev:** requires vitest ^5.0.0 (and vite as its peer dependency).
* **kcconfigs/biome:** reports/test-results and reports/coverage are no longer excluded by the default and svelte presets.
* **kcconfigs/biome:** Require Node.js 22 or newer.

### Features

* **kcconfigs/biome:** ignore Vitest 5 .vitest artifact directory ([ddc0c2d](https://github.com/kc-workspace/kcws/commit/ddc0c2de4e1a015b6cad56fc6f4f3a0184c697a2))
* **kcconfigs/biome:** stop excluding reports directories ([983a71d](https://github.com/kc-workspace/kcws/commit/983a71d8117007fcdf51a72ef4c5f6bd1405fbfd))


### Miscellaneous Chores

* **deps-dev:** migrate to Vitest 5 ([#253](https://github.com/kc-workspace/kcws/issues/253)) ([d443847](https://github.com/kc-workspace/kcws/commit/d443847eb69177469110f0da19cb9ada8fad8f18))
* **kcconfigs/biome:** require Node 22 ([ea343cf](https://github.com/kc-workspace/kcws/commit/ea343cf73b4cd24afe114d209274747b123a3b85))

## [2.0.6](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v2.0.5...@kcconfigs/biome+v2.0.6) (2026-09-14)


### Documentation

* **kcconfigs/biome:** add doc how to integrate with vscode for autofix ([7195768](https://github.com/kc-workspace/kcws/commit/7195768be9bcf5b8f40ab30b39e39053cb587936))

## [2.0.5](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v2.0.4...@kcconfigs/biome+v2.0.5) (2026-09-14)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.7 to 2.5.11 ([#227](https://github.com/kc-workspace/kcws/issues/227)) ([25dcfae](https://github.com/kc-workspace/kcws/commit/25dcfae79543746f01a39a2d8463643d2d662926))


### Bugfixes

* **kcconfigs/biome:** svelte preset links to non-existed file ([3f2f7bc](https://github.com/kc-workspace/kcws/commit/3f2f7bc292035e2e02b783d4bde976441d1cf1bb))


### Documentation

* **kcconfigs/biome:** refresh docs ([00f1e1c](https://github.com/kc-workspace/kcws/commit/00f1e1c8882828980ecde7ded950ae02ba7754ea))

## [2.0.4](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v2.0.3...@kcconfigs/biome+v2.0.4) (2026-08-22)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.6 to 2.5.7 ([#205](https://github.com/kc-workspace/kcws/issues/205)) ([025fbd5](https://github.com/kc-workspace/kcws/commit/025fbd552f6166290dabbbc9a30fb91b5c819ffa))
* **kcconfigs/biome:** relex rule on __mocks__ folder too ([5e83ecd](https://github.com/kc-workspace/kcws/commit/5e83ecda4e76f10d6b2c13935e26b7f2d6c296d6))


### Bugfixes

* **kcconfigs/biome:** useLiteralKeys should be disable everywhere ([07eb555](https://github.com/kc-workspace/kcws/commit/07eb555b49526067fffcf5d78a0f0422cdd03e4e))


### Code Refactoring

* change scripts from `:check` to `check:*` ([e904cd2](https://github.com/kc-workspace/kcws/commit/e904cd268f9935c784a9693b1ec12dd60f5e5fa3))

## [2.0.3](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v2.0.2...@kcconfigs/biome+v2.0.3) (2026-08-02)


### Performance Improvements

* **deps:** upgrade biome from 2.5.3 to 2.5.6 ([dc5e4ef](https://github.com/kc-workspace/kcws/commit/dc5e4efb2a521538f7bb27be922390a4ed67d53c))

## [2.0.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v2.0.1...@kcconfigs/biome+v2.0.2) (2026-07-28)


### Performance Improvements

* **deps-dev:** bump @biomejs/biome from 2.5.2 to 2.5.3 ([#186](https://github.com/kc-workspace/kcws/issues/186)) ([d742128](https://github.com/kc-workspace/kcws/commit/d7421284811bcd905d5024b947c3ceb52dffbaa0))

## [2.0.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v2.0.0...@kcconfigs/biome+v2.0.1) (2026-07-23)


### Performance Improvements

* **deps:** bump @biomejs/biome from 2.4.15 to 2.5.3 ([#171](https://github.com/kc-workspace/kcws/issues/171)) ([97638f0](https://github.com/kc-workspace/kcws/commit/97638f01c158a1a55c620edf1126480e314e783d))
* **kcconfigs/biome:** ignore .dist and lock files ([b0cbbcc](https://github.com/kc-workspace/kcws/commit/b0cbbcc2334f65524da8d4f52190e0ff4012d0d6))

## [2.0.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v1.0.2...@kcconfigs/biome+v2.0.0) (2026-07-13)


### ⚠ BREAKING CHANGES

* **kcconfigs/biome:** remove @kcconfigs/biome/features

### Features

* **kcconfigs/biome:** remove @kcconfigs/biome/features ([8ba6848](https://github.com/kc-workspace/kcws/commit/8ba68489e01c0139fe539bda59264daf050bbe93))


### Performance Improvements

* **kcconfigs/biome:** add *.test.* and *.spec.* relex rules ([f6a0138](https://github.com/kc-workspace/kcws/commit/f6a0138b888586a1dbfb1a02b0b523bad22a89a0))

## [1.0.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v1.0.1...@kcconfigs/biome+v1.0.2) (2026-07-06)


### Performance Improvements

* **deps:** bump @biomejs/biome from 2.4.10 to 2.4.15 ([#141](https://github.com/kc-workspace/kcws/issues/141)) ([dbbe17a](https://github.com/kc-workspace/kcws/commit/dbbe17a334f1ee2e43eb049ebeb0698c63e1d428))

## [1.0.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v1.0.0...@kcconfigs/biome+v1.0.1) (2026-06-02)


### Performance Improvements

* **kcconfigs/biome:** ignore claude local settings by default ([#112](https://github.com/kc-workspace/kcws/issues/112)) ([1730826](https://github.com/kc-workspace/kcws/commit/1730826bc5086f227cd54fc8a3df492cc4495706))
* **kcconfigs/biome:** update schema version in configuration to 2.4.10 ([9729c1a](https://github.com/kc-workspace/kcws/commit/9729c1a1cbfa514ac7e67678ce8d1f371e720a2e))

## [1.0.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v1.0.0-beta.1...@kcconfigs/biome+v1.0.0) (2026-04-06)


### Miscellaneous Chores

* **kcconfigs/biome:** force update v1.0.0-beta.1 =&gt; v1.0.0 ([7746712](https://github.com/kc-workspace/kcws/commit/77467128ce5f0c3bfa1422a52ef8f666241ed35b))

## [1.0.0-beta.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v0.2.2...@kcconfigs/biome+v1.0.0-beta.1) (2026-03-20)


### Documentation

* fix generated changelog have wrong issue repository link ([29da8b4](https://github.com/kc-workspace/kcws/commit/29da8b42cc6e65a5fae3d82c5019ca1218d6b2ee))
* **kcconfigs/biome:** add FIXME note regarding unresolved module issue ([f848cb9](https://github.com/kc-workspace/kcws/commit/f848cb9dd05eee2f16cc27b5ea6f616d59332988))


### Miscellaneous Chores

* **kcconfigs/biome:** force update v0.2.2 =&gt; v1.0.0-beta.1 ([1103936](https://github.com/kc-workspace/kcws/commit/11039368f188407692effb6ea5f3041b28b58fdb))

## [0.2.2](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v0.2.1...@kcconfigs/biome+v0.2.2) (2026-03-18)


### Features

* **kcconfigs/biome:** add new preset for Svelte ([481a767](https://github.com/kc-workspace/kcws/commit/481a7677e2b3a2a905be72e8e54ef0a74a68e2ca))
* **kcconfigs/biome:** restructure presets and add features support ([79657d6](https://github.com/kc-workspace/kcws/commit/79657d6b37da47cbecd062ef10c9a42f3f99d873))


### Performance Improvements

* **deps:** update biome schema version from 2.3.10 to 2.4.6 across all packages ([909ff7e](https://github.com/kc-workspace/kcws/commit/909ff7ede64869a571dac9969169067e8d4b7fbc))


### Bugfixes

* **kcconfigs/biome:** use exact file instead of glob (mitigate biomejs/biome#9370) for now ([0112559](https://github.com/kc-workspace/kcws/commit/0112559d88599891ece777979f05c2327d3d72da))


### Documentation

* **kcconfigs/biome:** update invalid link ([87c4431](https://github.com/kc-workspace/kcws/commit/87c44319756f7e6bfd412d438b8d8009bd8758df))

## [0.2.1](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v0.2.0...@kcconfigs/biome+v0.2.1) (2026-01-13)


### Performance Improvements

* **kcconfigs/biome:** ignore release-please config from biome by default ([15fda2e](https://github.com/kc-workspace/kcws/commit/15fda2ee3821371456cb3093597825716c3b279f))


### Documentation

* add package version and changelog to documentation site ([722fab5](https://github.com/kc-workspace/kcws/commit/722fab5e2472b7d4e4fd5ba446c369f36bd1b4f1))

## [0.2.0](https://github.com/kc-workspace/kcws/compare/@kcconfigs/biome+v0.1.1...@kcconfigs/biome+v0.2.0) (2026-01-10)


### ⚠ BREAKING CHANGES

* **kcconfigs/biome:** Use @kcconfigs/biome instead of @kcconfigs/biome/default when use shared config

### Performance Improvements

* **config:** remove typedoc on package level, only use root level ([b24e48f](https://github.com/kc-workspace/kcws/commit/b24e48f5c03ee8e095dc795f3b7643d5adce406a))
* **kcconfigs/biome:** remove /default exports and add typedoc conditions ([5e1ab7d](https://github.com/kc-workspace/kcws/commit/5e1ab7d9be478fedbb29d2e68801c7689cd39882))
* **kcconfigs/biome:** simplify config ([92e6f77](https://github.com/kc-workspace/kcws/commit/92e6f7768b96d4231a3045cf1957b7f71dc60418))


### Bugfixes

* **config:** update schema version from 2.3.8 to 2.3.10 across all biome configuration files ([751ee20](https://github.com/kc-workspace/kcws/commit/751ee207527ed05720ad415927e0b0f27bdf9bdf))


### Documentation

* **kcconfigs/biome:** add readme guide how to use the package ([0c71272](https://github.com/kc-workspace/kcws/commit/0c712725a63712955cc31ecc52f5a51766200b33))
* remove tab from readme file ([24614a3](https://github.com/kc-workspace/kcws/commit/24614a327a62c7e3f01e59539e6c927f86b7c8bd))
* update changelog to fix invalid url ([7f14bb5](https://github.com/kc-workspace/kcws/commit/7f14bb520342dc1dfb546a166bf64ef8a357451e))

## 0.1.1 (2025-12-28)


### Bugfixes

* **kcconfigs/biome:** release-please manifest files to ignore config ([800e2df](https://github.com/kc-workspace/kcws/commit/800e2df4f4522825276d6bc142c1b2ccef59a98e))
* update all `@kcconfigs` description so it trigger new deployment with new tag separator ([cf5be8c](https://github.com/kc-workspace/kcws/commit/cf5be8cc02fba8becb7e8f31fd6f3a741c0f0b95))


### Documentation

* fix invalid link in changelog ([79a6b46](https://github.com/kc-workspace/kcws/commit/79a6b4664d6405c0a3c54875dc4769e6da2b7d94))

## [0.1.0](https://github.com/kc-workspace/kcws/compare/%40kcconfigs/biome%23v0.1.0-beta.0...%40kcconfigs/biome%23v0.1.0) (2025-12-26)


### Performance Improvements

* **kcconfigs/biome:** disable fix for useLiteralKeys rule for now ([e777f5c](https://github.com/kc-workspace/kcws/commit/e777f5c8b104e402892de74816f4e38be1f66d74))


### Bugfixes

* **kcconfigs/biome:** disable useLiteralKeys as conflicts with ts(4111) ([dc8a8ce](https://github.com/kc-workspace/kcws/commit/dc8a8ce354ecf234c00989e95b0585e51a434ba9))


### Miscellaneous Chores

* **kcconfigs/biome:** force package version out of beta ([d9a4fb7](https://github.com/kc-workspace/kcws/commit/d9a4fb79c32115298dc329923e6f45033c0242b2))

## 0.1.0-beta.0 (2025-12-20)


### Features

* **core:** move all packages into packages/* directory ([58230cd](https://github.com/kc-workspace/kcws/commit/58230cd286d0dea953d232806c91508ebfc57701))


### Performance Improvements

* **config:** add editorconfig and configure biome to honor it ([22d6a85](https://github.com/kc-workspace/kcws/commit/22d6a85061f1733b3370640ba2eb989a28b778d1))


### Bugfixes

* homepage contains invalid url ([0ee37d6](https://github.com/kc-workspace/kcws/commit/0ee37d641fe5b04fb019099915c8aa3ddfed3be7))
* trigger re-release please ([65447a7](https://github.com/kc-workspace/kcws/commit/65447a776ed2f8638f6f35a4d00277d407143114))


### Reverts

* remove @kcconfigs/biome release ([4bbe0b1](https://github.com/kc-workspace/kcws/commit/4bbe0b16eadc1ed6817e0347d37f51a0e65a3729))
* remove released @kcconfigs/biome ([82b87c2](https://github.com/kc-workspace/kcws/commit/82b87c20d0e14a5353bda7e91e3dcfad594370fc))
