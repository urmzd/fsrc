# Changelog

<!-- sr:release 4.0.6 -->
## 4.0.6 (2026-12-21)

### Bug Fixes

- **release**: keep staged binaries out of the Cargo package (#32) ([e9dcdce](https://github.com/urmzd/fsrc/commit/e9dcdce1cbd7529b4b4ea115b11e703bb4161d76))

[Full Changelog](https://github.com/urmzd/fsrc/compare/v4.0.5...v4.0.6)


<!-- sr:release 4.0.5 -->
## 4.0.5 (2026-12-20)

### Bug Fixes

- **action**: authenticate the release lookup with the supplied token (#31) ([8bf6cf3](https://github.com/urmzd/fsrc/commit/8bf6cf3cb854af5f3b622f07650ba9f56570c9f8))

### Misc

- **cargo**: add crates.io keywords and categories for search (#30) ([c6e84b0](https://github.com/urmzd/fsrc/commit/c6e84b00f28287d75ae5554222132084599f259f))
- use anyshot, the new tool names (#29) ([ff7b081](https://github.com/urmzd/fsrc/commit/ff7b081c81fada1a7aa552c804cc4d45347a2717))
- **release**: pin actions and keep caches out of the publishing job (#28) ([c90ce1d](https://github.com/urmzd/fsrc/commit/c90ce1d909712edfe4e6abb118aac4d53b79603d))
- **showcase**: recapture screenshots (#27) ([51c159f](https://github.com/urmzd/fsrc/commit/51c159fcc4ed22dc4363930b319e2970e448cfa3))

[Full Changelog](https://github.com/urmzd/fsrc/compare/v4.0.4...v4.0.5)


## 4.0.4 (2026-10-29)

### Bug Fixes

- **deps**: patch vulnerable dependencies (#26) ([7db016f](https://github.com/urmzd/fsrc/commit/7db016f69391a5e74b7e2f93e1662f469316da19))

[Full Changelog](https://github.com/urmzd/fsrc/compare/v4.0.3...v4.0.4)


## 4.0.3 (2026-10-27)

### Bug Fixes

- **release**: build binaries from the bumped version (#25) ([1efdfd0](https://github.com/urmzd/fsrc/commit/1efdfd0a446f6a7707b74f7cab8b0bb170c899f6))

### Misc

- **readme**: align with fleet standard (#24) ([9e00355](https://github.com/urmzd/fsrc/commit/9e00355ec2668a58d6b90fd6b302a8434037fb5a))
- **deps**: bump actions/checkout from 6 to 7 (#21) ([2e3f2a8](https://github.com/urmzd/fsrc/commit/2e3f2a8c380de2a8f594fb82c2899dbfc2437ff7))
- **release**: read the sr-releaser key from the release environment (#23) ([9836ac2](https://github.com/urmzd/fsrc/commit/9836ac2bb0548881d9da465c9136a49a40cae243))
- upgrade urmzd/sr action to v9 (#22) ([14eebaa](https://github.com/urmzd/fsrc/commit/14eebaa3c4a94157872d3a4d2f16047a5c92c968))
- bump GitHub Actions to Node 24 majors and switch app token to client-id ([90f96f0](https://github.com/urmzd/fsrc/commit/90f96f035b380247857dc4bdaf024fef052a7906))

[Full Changelog](https://github.com/urmzd/fsrc/compare/v4.0.2...v4.0.3)


## 4.0.2 (2026-05-25)

### Refactoring

- move cargo publish into sr hooks.post_release ([8595caa](https://github.com/urmzd/fsrc/commit/8595caaeb2350fefd0bfab62507b569bd532222d))

### Misc

- **showcase**: rename showcase image to after for before/after pairing ([e447ae7](https://github.com/urmzd/fsrc/commit/e447ae73adab25a0f1d5760c9244ebec2f258146))
- **ci**: bump sr to v8, typed cargo publisher, literal artifact paths, mode: plan ([2f66239](https://github.com/urmzd/fsrc/commit/2f66239856eb93dd46568150c72433aa6ba3e19f))
- **ci**: drop force input, move artifacts into sr.yaml ([ede57b2](https://github.com/urmzd/fsrc/commit/ede57b24b54214226379b0be61ce583ffbcc9a81))
- **community**: add GitHub community-health files ([e975fca](https://github.com/urmzd/fsrc/commit/e975fca34d3e718e6371982f85e54946ef5e2d82))
- **fix**: standardize README format ([189d862](https://github.com/urmzd/fsrc/commit/189d862f8d8205202b833adc111b54dec878ebfa))
- remove pre-commit config and update docs ([eec3f0b](https://github.com/urmzd/fsrc/commit/eec3f0b1715915b109c32a4971ac28a31429c5eb))

[Full Changelog](https://github.com/urmzd/fsrc/compare/v4.0.1...v4.0.2)


## 4.0.1 (2026-04-16)

### Bug Fixes

- **ci**: migrate sr v4 to v7 for artifact and input support (#20) ([a608161](https://github.com/urmzd/fsrc/commit/a6081617cfe67a7383689e4c556c01d8871af1cc))
- skip git config in dry-run mode ([bac674f](https://github.com/urmzd/fsrc/commit/bac674f5de73754f000dbc07f8cf010b4825ce39))
- **ci**: stage Cargo.lock in release to fix cargo publish ([246f102](https://github.com/urmzd/fsrc/commit/246f102ea52fbe3ff368e6cd2b89f6afa4adfe70))

### Refactoring

- inline agentspec-update (#18) ([5d50660](https://github.com/urmzd/fsrc/commit/5d5066037ccc9923fa2ed73a9c44e4c365ad6a8a))

### Misc

- migrate sr config and action to v4 ([dc9da81](https://github.com/urmzd/fsrc/commit/dc9da81d240e266e16ad64a9f8a8833ecfcfebff))

[Full Changelog](https://github.com/urmzd/fsrc/compare/v4.0.0...v4.0.1)


## 4.0.0 (2026-04-12)

### Breaking Changes

- rename embed-src to fsrc ([5f9b60a](https://github.com/urmzd/fsrc/commit/5f9b60ae0e6d7ea5055297a987f127e306c81c93))

### Bug Fixes

- **ci**: fix formatting and skip builds for non-releasable commits ([c2bb504](https://github.com/urmzd/fsrc/commit/c2bb5046cd0213b1f20ee9768d9cf3bae0efd414))

### Miscellaneous

- commit Cargo.lock to fix release pipeline ([fa3d5cf](https://github.com/urmzd/fsrc/commit/fa3d5cff06be19705ff6fe0d4320eddce71bec18))

[Full Changelog](https://github.com/urmzd/fsrc/compare/v3.6.1...v4.0.0)


## 3.6.1 (2026-04-09)

### Bug Fixes

- **ci**: remove --allow-dirty from cargo publish ([f49f366](https://github.com/urmzd/embed-src/commit/f49f366b1ca80a8aa59195331ff6b40a25d24f40))

[Full Changelog](https://github.com/urmzd/embed-src/compare/v3.6.0...v3.6.1)


## 3.6.0 (2026-04-09)

### Features

- **cli**: add agentspec-update dep; update docs for run subcommand ([4c6ce36](https://github.com/urmzd/embed-src/commit/4c6ce36580dfe028f2be0050d669d000d87e50ed))

### Bug Fixes

- **docs**: update references to use 'run' subcommand ([0598ee9](https://github.com/urmzd/embed-src/commit/0598ee9511c8b9dc8b95825ea0c256e774515372))
- **ci**: update integration test to use 'run' subcommand ([0ce833f](https://github.com/urmzd/embed-src/commit/0ce833fd4f33c1a486f7d6895240e43aaf0d38b3))
- **build**: correct install command to use cargo install ([800334f](https://github.com/urmzd/embed-src/commit/800334fcfec6ab05d9b55f70c0317449ea938230))

### Refactoring

- **cli**: replace --self-update flag with update/version subcommands ([a37f2a4](https://github.com/urmzd/embed-src/commit/a37f2a49d8041bd028f819623a5ad212fbbe4f12))

[Full Changelog](https://github.com/urmzd/embed-src/compare/v3.5.4...v3.6.0)


## 3.5.4 (2026-04-06)

### Bug Fixes

- **action**: hardcode public GitHub URLs for binary download ([b526c59](https://github.com/urmzd/embed-src/commit/b526c59e3e2b5bdf3b2ae3743011a29c484a60ec))

[Full Changelog](https://github.com/urmzd/embed-src/compare/v3.5.3...v3.5.4)


## 3.5.3 (2026-04-06)

### Refactoring

- simplify release tag resolution in action ([2905939](https://github.com/urmzd/embed-src/commit/29059391941d36dd706f408eb5ffb80a6066d7bf))

### Miscellaneous

- add linguist overrides to fix language stats (#17) ([916f5da](https://github.com/urmzd/embed-src/commit/916f5da97bb5a3eeb5d4df1e1a704fa5595df979))
- remove unused ui::header function (#16) ([403cf6c](https://github.com/urmzd/embed-src/commit/403cf6c3b8a517534fe4ceb1582b7d5f5e6a47e1))
- **deps**: bump actions/create-github-app-token from 1 to 3 ([d069408](https://github.com/urmzd/embed-src/commit/d06940808662ea4dde2834aa8d57265f1b04bb6a))

[Full Changelog](https://github.com/urmzd/embed-src/compare/v3.5.2...v3.5.3)


## 3.5.2 (2026-04-02)

### Bug Fixes

- authenticate API curl requests for cross-org support ([87167f1](https://github.com/urmzd/embed-src/commit/87167f16b90434dc3462a464267d0296cd4ec5ed))

[Full Changelog](https://github.com/urmzd/embed-src/compare/v3.5.1...v3.5.2)


## 3.5.1 (2026-04-01)

### Bug Fixes

- **action**: handle floating tag resolution under pipefail ([d3e0662](https://github.com/urmzd/embed-src/commit/d3e06620ec404f8aac104de71111934b086f5c4b))
- **action**: remove auth from release API calls for cross-repo compatibility ([ce8fe5b](https://github.com/urmzd/embed-src/commit/ce8fe5b031142ec2e38a794df0b9167b328faae2))

### Refactoring

- normalize action.yml with floating tag resolution and consistent metadata ([d912caa](https://github.com/urmzd/embed-src/commit/d912caa3a0706197e55e8c1dae8d35adec58b38d))

### Miscellaneous

- add diagnostic logging to action.yml ([c61186f](https://github.com/urmzd/embed-src/commit/c61186fb6c518a87767ff2f5666af0f4c9c16554))

[Full Changelog](https://github.com/urmzd/embed-src/compare/v3.5.0...v3.5.1)


## 3.5.0 (2026-03-30)

### Features

- verify sha256 checksum after binary download ([58c9cc4](https://github.com/urmzd/embed-src/commit/58c9cc47c78de81c8c46211cb0e02c9f6e3e11a7))

[Full Changelog](https://github.com/urmzd/embed-src/compare/v3.4.2...v3.5.0)


## 3.4.2 (2026-03-30)

### Bug Fixes

- pass action context through env for composite action compatibility ([50a7b31](https://github.com/urmzd/embed-src/commit/50a7b313152a30c79b321402232afb8fe3078ada))

### Miscellaneous

- update sr action from v2 to v3 ([4a399d7](https://github.com/urmzd/embed-src/commit/4a399d7ae4229f77bbc43c6ffb0a0ca753093ca8))

[Full Changelog](https://github.com/urmzd/embed-src/compare/v3.4.1...v3.4.2)


## 3.4.1 (2026-03-30)

### Bug Fixes

- download binary from floating tag instead of latest release ([e8a280b](https://github.com/urmzd/embed-src/commit/e8a280b7e5e3874f9d38e7339c1fa8dd63850b32))

### Miscellaneous

- bump Cargo.lock to v3.4.0 and add crates.io badge ([9926739](https://github.com/urmzd/embed-src/commit/9926739914d15ecf81a5ce664618d0a196af9cba))

[Full Changelog](https://github.com/urmzd/embed-src/compare/v3.4.0...v3.4.1)


## 3.4.0 (2026-03-29)

### Features

- **cli**: add --output flag for file redirection ([d2c3e04](https://github.com/urmzd/embed-src/commit/d2c3e040e0c072d0b1fe9002b2517df6e68d240d))

### Documentation

- **showcase**: switch teasr scenes to markdown variant ([259118d](https://github.com/urmzd/embed-src/commit/259118d59c2cce8fe3abb3109c0f09f3765e3a88))
- **showcase**: add demo project and refresh showcase visuals ([8166b98](https://github.com/urmzd/embed-src/commit/8166b986dac379b257da46ce1e0d74bd2cd5760b))
- update README ([756bb9a](https://github.com/urmzd/embed-src/commit/756bb9a39fdb7ad2bf6956c32f3b8d066d1c3a66))
- **skills**: align SKILL.md with agentskills.io spec ([7f9a8bf](https://github.com/urmzd/embed-src/commit/7f9a8bf4290fd81860ee63d7833c5dfe791af638))

### Miscellaneous

- standardize sr.yaml — add refactor bump, remove chore bump ([d1e6b2a](https://github.com/urmzd/embed-src/commit/d1e6b2a8eb9da07d18ae592baf0bf3e460ce1d51))
- **examples**: update action reference to v3 ([6b1bf99](https://github.com/urmzd/embed-src/commit/6b1bf9959f1108292011949218379bf1fbca0283))
- **ci**: add git hooks for conventional commits ([acb9505](https://github.com/urmzd/embed-src/commit/acb9505b5511b09eca80081900288059200c9185))
- use sr-releaser GitHub App for release workflow (#10) ([6e996c9](https://github.com/urmzd/embed-src/commit/6e996c944f05b3dede26c74a366351add024585d))
- update semantic-release action to sr@v2 ([47f0678](https://github.com/urmzd/embed-src/commit/47f0678e481073332a0dad41230199914046de8b))
- **deps**: bump urmzd/semantic-release from 1 to 2 ([6714984](https://github.com/urmzd/embed-src/commit/6714984bc1a252406e43cfcef9af9dd584eea7a0))
- **justfile**: add Justfile with standardized recipes ([35c3a1a](https://github.com/urmzd/embed-src/commit/35c3a1af35075a64b445f416d5660b7123712cda))

[Full Changelog](https://github.com/urmzd/embed-src/compare/v3.3.1...v3.4.0)


## 3.3.1 (2026-03-22)

### Documentation

- add showcase screenshot ([bd6144e](https://github.com/urmzd/embed-src/commit/bd6144eab7105a4f0ec7feda0286ff7117001f95))
- add showcase section to README ([0c8c63b](https://github.com/urmzd/embed-src/commit/0c8c63b6d5abc72f6ecd58667c99b4dd363de56c))

### Miscellaneous

- **teasr**: restructure configuration with font and interaction support ([4e66225](https://github.com/urmzd/embed-src/commit/4e662256cddd597ad1eff2ff268068623d4f8624))

[Full Changelog](https://github.com/urmzd/embed-src/compare/v3.3.0...v3.3.1)


## 3.3.0 (2026-03-21)

### Features

- add styled terminal output matching sr UI standard ([86172af](https://github.com/urmzd/embed-src/commit/86172aff10968aecd5d92a1f3843b079cbf82536))

[Full Changelog](https://github.com/urmzd/embed-src/compare/v3.2.2...v3.3.0)


## 3.2.2 (2026-03-18)

### Bug Fixes

- **action**: install binary to ~/.local/bin instead of /usr/local/bin ([543663b](https://github.com/urmzd/embed-src/commit/543663b6a5899bb0c641758a7da042b350c90db3))

[Full Changelog](https://github.com/urmzd/embed-src/compare/v3.2.1...v3.2.2)


## 3.2.1 (2026-03-16)

### Bug Fixes

- **ci**: checkout release tag in publish job ([9fc148e](https://github.com/urmzd/embed-src/commit/9fc148ece12fab1f437c8b88b48667c37f019dc0))

[Full Changelog](https://github.com/urmzd/embed-src/compare/v3.2.0...v3.2.1)


## 3.2.0 (2026-03-16)

### Features

- add line-range selection with lines attribute ([0da7736](https://github.com/urmzd/embed-src/commit/0da77365c0e71843299f0fad012864070bf1ef71))

### Documentation

- add AGENTS.md and agent skill for Claude Code ([2e72f73](https://github.com/urmzd/embed-src/commit/2e72f73849043e7fde438fcf1d87e5e0a68a0570))
- add Installation section and promote CLI Usage to top-level ([4b8cb1d](https://github.com/urmzd/embed-src/commit/4b8cb1d01c72efd16aa6a0a538723464b5eea8e7))

### Miscellaneous

- fix formatting in integration tests ([1fd71e4](https://github.com/urmzd/embed-src/commit/1fd71e43ec0966886c721ce8abd2026cd4efd041))
- standardize project files and README header ([26c2cc8](https://github.com/urmzd/embed-src/commit/26c2cc83536886b35942541638b7ab2d6ffd0519))
- switch to trusted publishing for crates.io ([d415298](https://github.com/urmzd/embed-src/commit/d415298e499aa27958df090642445dad22a7ed48))
- standardize GitHub Actions workflows ([174e47a](https://github.com/urmzd/embed-src/commit/174e47a61b68cb3063cf58b78e8f03e1fc45bf0f))
- move crates.io publish to separate job so build is never blocked ([dd63991](https://github.com/urmzd/embed-src/commit/dd6399112a2dfb06b91478a72c022f205fa52d8d))
- inline build matrix into release.yml, remove build.yml ([95cf94e](https://github.com/urmzd/embed-src/commit/95cf94e18d1b3a6bfb10ffc6aca0d42b4bbb0587))

[Full Changelog](https://github.com/urmzd/embed-src/compare/v3.1.1...v3.2.0)


## 3.1.1 (2026-02-25)

### Bug Fixes

- trigger binary builds from release workflow ([7f1d21f](https://github.com/urmzd/embed-src/commit/7f1d21f1243332e09462a58eb20aa84a0adf3f6f))


## 3.1.0 (2026-02-25)

### Features

- add install script and switch Linux builds to musl ([0f9a160](https://github.com/urmzd/embed-src/commit/0f9a160d5774580d74a1522115de985b6f6ed977))

### Bug Fixes

- correct linux binary target and shellcheck warnings ([1622fc8](https://github.com/urmzd/embed-src/commit/1622fc875da2116bc2e77bd8141d921e37b499ef))


## 3.0.0 (2026-02-22)

### Breaking Changes

- rename to embed-src ([ee9b406](https://github.com/urmzd/embed-src/commit/ee9b4069dee10dce7388f0a231dbda88f1df2535))

### Miscellaneous

- sync Cargo.lock ([d449f7c](https://github.com/urmzd/embed-src/commit/d449f7c071c14a3f6c75f198b4210c88055ce54e))


## 2.1.4 (2026-02-22)

### Miscellaneous

- remove MIT license to resolve dual-license conflict ([846b5a0](https://github.com/urmzd/embed-it/commit/846b5a0cc777f6bc2f16a783d6fa770ae5a320b8))
- split release and build workflows ([8aa03ab](https://github.com/urmzd/embed-it/commit/8aa03abc5be2279899d8685eb5c3cd7987fa69f5))


## 2.1.3 (2026-02-22)

### Miscellaneous

- add sensitive paths to .gitignore ([accc359](https://github.com/urmzd/embed-it/commit/accc3593e1026c450104e500c87e73875e0e4c4b))
- allow dirty working directory for cargo publish ([06d8216](https://github.com/urmzd/embed-it/commit/06d8216ea9d96f67865e5100565c31ab678b0b51))


## 2.1.2 (2026-02-11)

### Bug Fixes

- move pre-release steps to CI workflow, remove hooks config ([3d7f19e](https://github.com/urmzd/embed-it/commit/3d7f19e5bf0c7eb277d8d8677fbbfd9c5c3d2e6c))

### Miscellaneous

- update semantic-release action to v1 ([1ad2acf](https://github.com/urmzd/embed-it/commit/1ad2acfeb7b24402687184dceff8b07d986c494b))


## 2.1.1 (2026-02-11)

### Miscellaneous

- update Cargo.toml license to Apache-2.0 ([f451246](https://github.com/urmzd/embed-it/commit/f4512463d70c1858d4e6f9ea50300cbb252aa712))
- license under Apache 2.0 ([762abbc](https://github.com/urmzd/embed-it/commit/762abbc86726e73289683b568d2d890066496f7d))


## 2.1.0 (2026-02-11)

### Features

- use native artifacts upload, floating tags, and force re-release ([b212637](https://github.com/urmzd/embed-it/commit/b2126376f5b76d4cdc7eb1c1a0e1f1d29207fb3a))


## 2.0.0 (2026-02-09)

### Breaking Changes

- remove update_version_refs.sh and bump to v2 ([83abc89](https://github.com/urmzd/embed-it/commit/83abc8989950430277865fb66215e0c18275dbc1))

### Contributors

- @urmzd


## 1.5.0 (2026-02-09)

### Features

- add floating major-version tag and multi-comment-style integration tests ([f5c79d1](https://github.com/urmzd/embed-it/commit/f5c79d1469f50c73fcaaca1e957af903bb2b0354))

### Bug Fixes

- skip directives inside fenced code blocks and fix stale example paths ([c4c8ca6](https://github.com/urmzd/embed-it/commit/c4c8ca67d0319aa263eeec97ff1c42a18ccf3e71))
- fix CI integration test, add cargo publish, clean up examples and README ([9464e35](https://github.com/urmzd/embed-it/commit/9464e35b8a0d2bafbba5dd90e22b3cfdabcd8cda))

### Contributors

- @urmzd


## 2.0.0 (unreleased)

### Breaking Changes

- **Rename**: `embed-md` is now `embed-it` — the tool is no longer markdown-only.
- **Marker syntax**: `<!-- embedmd src="..." -->` / `<!-- /embedmd -->` is now `embed-it src="..."` / `/embed-it` (comment-agnostic).
- **Raw by default**: Content is inserted raw. Use `fence`, `fence="auto"`, or `fence="lang"` to wrap in code fences.
- **Action input**: `markdown-files` is now `files`.

### Features

- **Any file type**: Embed into markdown, YAML, Python, Rust, shell scripts, or any text file.
- **`fence` attribute**: Opt-in code fencing with auto-detection or explicit language.
- **Comment-agnostic markers**: Works with `//`, `#`, `/* */`, `--`, `<!-- -->`, or any comment style.

## 1.4.0 (2026-02-08)

### Features

- rewrite embed-md in Rust ([2a0dfb7](https://github.com/urmzd/embed-md/commit/2a0dfb710d69d941dc1d2b0eb30a3f81c152d4f0))

### Bug Fixes

- apply cargo fmt formatting ([b705643](https://github.com/urmzd/embed-md/commit/b705643773d7b26a80cb980741233a3ccded5299))
- **examples**: remove embedded content to show clean embed markers ([681e522](https://github.com/urmzd/embed-md/commit/681e5226a1b7b6259cb3f2a1b6662b3583b42074))
- **ci**: use urmzd/semantic-release action instead of calling sr directly ([341fa66](https://github.com/urmzd/embed-md/commit/341fa6695f703c2b082ffafc1d4985268067de6b))
- **ci**: assert no drift instead of asserting changes in example ([698f7b3](https://github.com/urmzd/embed-md/commit/698f7b3888ec47e3336296ca519e22983ead9a7a))
- use dynamic code fence length to avoid nested fence collisions ([27bdaeb](https://github.com/urmzd/embed-md/commit/27bdaeb1e03728b0b73e59a6a14bbde740b0e679))
- **ci**: run CLI directly instead of invoking composite action ([57857ce](https://github.com/urmzd/embed-md/commit/57857ce19afe77410685cd0dbc4ae064c614c439))

### Documentation

- regenerate CHANGELOG.md from tag history ([8eb5480](https://github.com/urmzd/embed-md/commit/8eb5480bf6c3f8f68994578c06b7a221d0efde02))
- update action definition, README, and examples for Rust rewrite ([4555cdc](https://github.com/urmzd/embed-md/commit/4555cdcde4cfdda1ccd530a471e07c39aa88394d))

### Miscellaneous

- parallelize fmt/lint/test checks and remove redundant release build ([1135edb](https://github.com/urmzd/embed-md/commit/1135edb3acb710e67c7ea9e3796186ea53334592))
- update CI/CD and config for Rust + semantic-release ([7087c15](https://github.com/urmzd/embed-md/commit/7087c158b1065592b31a686879e0786289941b5e))
- remove Node.js artifacts and Docker-based action ([5ff94f9](https://github.com/urmzd/embed-md/commit/5ff94f9cfe54990bf2de97618782774434a9cf09))

### Contributors

- @urmzd


## 1.3.4 (2024-01-17)

### Bug Fixes

- ensure default VERSION always exists ([51e6255](https://github.com/urmzd/embed-md/commit/51e6255164c6a952110160eb08316a92d9aa9ccc))

### Documentation

- update README.md ([3d0eb33](https://github.com/urmzd/embed-md/commit/3d0eb3354d175276d5430b3fc16566cda3e38e34))
- describe README.md ([084e110](https://github.com/urmzd/embed-md/commit/084e110e2e313d181ceb1a307008d3521f175bff))

### Contributors

- @urmzd

[Full Changelog](https://github.com/urmzd/embed-md/compare/v1.3.3...v1.3.4)

## 1.3.3 (2024-01-13)

### Bug Fixes

- git commit-message ([7f84f22](https://github.com/urmzd/embed-md/commit/7f84f223008462aa1fc72d8a17408db124739607))

### Contributors

- @urmzd

[Full Changelog](https://github.com/urmzd/embed-md/compare/v1.3.2...v1.3.3)

## 1.3.2 (2024-01-13)

### Bug Fixes

- update references before pushing up ([4d57617](https://github.com/urmzd/embed-md/commit/4d576172f2ecbcf9db86ca33c6d28129d2c2764a))

### Contributors

- @urmzd

[Full Changelog](https://github.com/urmzd/embed-md/compare/v1.3.1...v1.3.2)

## 1.3.1 (2024-01-13)

### Bug Fixes

- add final git push ([b0d2459](https://github.com/urmzd/embed-md/commit/b0d2459001b5ac3be0ec05c0854430de0d40241e))

### Contributors

- @urmzd

[Full Changelog](https://github.com/urmzd/embed-md/compare/v1.3.0...v1.3.1)

## 1.3.0 (2024-01-13)

### Features

- dry run ([a9582bb](https://github.com/urmzd/embed-md/commit/a9582bb946353183e527dd707d1542752982cd70))

### Bug Fixes

- **entry**: ensure staged diff ([81feb06](https://github.com/urmzd/embed-md/commit/81feb069fa9411f5fc08e34405e6a465296b560c))
- syntax ([d9d4e02](https://github.com/urmzd/embed-md/commit/d9d4e0203e0f3f3cee144ea3da3d46b7319a2325))
- examples ([2cee528](https://github.com/urmzd/embed-md/commit/2cee528e4b12f87fd847c6d2831b2a3359f1f3af))
- permission errors ([0baef5e](https://github.com/urmzd/embed-md/commit/0baef5e0642e9829a146fab3f3c2a7731d7897c4))
- ensure /github is considered safe ([1156862](https://github.com/urmzd/embed-md/commit/115686219bc0eaae9ef5e63a2335dd5387246fb3))

### Contributors

- @urmzd

[Full Changelog](https://github.com/urmzd/embed-md/compare/v1.2.3...v1.3.0)

## 1.2.3 (2024-01-12)

### Bug Fixes

- ensure latest version is pushed up ([b9100de](https://github.com/urmzd/embed-md/commit/b9100def95c548b91311d36d45ee2cd23ff9c1b4))
- use self reference ([fb0bab4](https://github.com/urmzd/embed-md/commit/fb0bab412afd5db5cee94fd931989bf9641d8643))

### Miscellaneous

- update version to 1.2.3 ([485a047](https://github.com/urmzd/embed-md/commit/485a047a42a0ac269ae237d66a3aeee47cdd74d7))

### Contributors

- @urmzd
- @github-actions[bot]

[Full Changelog](https://github.com/urmzd/embed-md/compare/v1.2.2...v1.2.3)

## 1.2.2 (2024-01-12)

### Bug Fixes

- continue on error for npm version ([86ab56f](https://github.com/urmzd/embed-md/commit/86ab56f997a5fa9e4e162676fac5b79a113a552a))
- workdir ([6aba7e6](https://github.com/urmzd/embed-md/commit/6aba7e6d06bb228fc906af23d8f36451ebe46a99))
- script pathing ([7304f39](https://github.com/urmzd/embed-md/commit/7304f395bca78be27bea1a530e588d992eb7f904))
- **ci**: path references ([325b94f](https://github.com/urmzd/embed-md/commit/325b94f83786c95a3852c1cb7a7cfb266113208b))
- **ci**: ensure correct version is built ([019b124](https://github.com/urmzd/embed-md/commit/019b1244e87923748e6b3dfe7a723f97b237148d))
- ci workflow ([b26b4a0](https://github.com/urmzd/embed-md/commit/b26b4a0c14a025cfdd09272eddff15b8f9138e09))
- avoid permission issues ([89c3037](https://github.com/urmzd/embed-md/commit/89c30375115971e16b589b82a9b88e854db0cd28))
- ensure dependencies are installed ([7f89173](https://github.com/urmzd/embed-md/commit/7f89173a208f7ea26765526d3146ebb659a9f52a))
- update_version script ([e4241f6](https://github.com/urmzd/embed-md/commit/e4241f683a008f97a15301bb52d204ddecd4a11f))

### Miscellaneous

- run self ([6d67cd4](https://github.com/urmzd/embed-md/commit/6d67cd446db8e53f7edf347db08dd4008885cee6))
- update version to 1.2.2 ([e51871f](https://github.com/urmzd/embed-md/commit/e51871f9071427fb61b4a791e2ecc7f76937c5ee))
- fix condition ([8992d11](https://github.com/urmzd/embed-md/commit/8992d1194bf731cba6be9b05ca82326a128f3afa))
- prepare release ([c64ffed](https://github.com/urmzd/embed-md/commit/c64ffede96009a7a283e932f28b09bea5c697040))
- ensure package.json is updated ([94d3b35](https://github.com/urmzd/embed-md/commit/94d3b357501af8b98a0a5ae050d45058ad673ab7))

### Contributors

- @urmzd
- @github-actions[bot]

[Full Changelog](https://github.com/urmzd/embed-md/compare/v1.2.1...v1.2.2)

## 1.2.1 (2024-01-09)

### Bug Fixes

- **release**: define setps for ci.yml ([49bbd83](https://github.com/urmzd/embed-md/commit/49bbd832a6c84e0e7a332ac71e7a813da4b31b2d))

### Contributors

- @urmzd

[Full Changelog](https://github.com/urmzd/embed-md/compare/v1.2.0...v1.2.1)

## 1.2.0 (2024-01-08)

### Features

- ensure changes are pushed ([a71289f](https://github.com/urmzd/embed-md/commit/a71289f2fa674581af50ec0792b26346ebd65bc4))

### Bug Fixes

- ignore commit ([1d5331b](https://github.com/urmzd/embed-md/commit/1d5331bc58b358004c094e66b7b967a501f5b910))
- ensure packag is updated ([9be658a](https://github.com/urmzd/embed-md/commit/9be658a3e6922a1c69fc8c99acfbf24b7a9c6556))
- ci add angular support ([0717315](https://github.com/urmzd/embed-md/commit/07173156ed3ac48f9d65eec5e76f3d94cdff1394))
- releaserc ([cb6c4db](https://github.com/urmzd/embed-md/commit/cb6c4db2ae3154ad8e74fd99ff1a936a5523ca19))
- ensure version is updated ([1182978](https://github.com/urmzd/embed-md/commit/1182978fa086496d85a4ea3b30225bb0a16414c5))

### Refactoring

- split steps ([42685ce](https://github.com/urmzd/embed-md/commit/42685ce0ae7901a9967687c67b25c6642ed4e5be))

### Miscellaneous

- commit only when changes occur ([df1a2f4](https://github.com/urmzd/embed-md/commit/df1a2f4fa88c132a1eb4ef5d0629acd72c01c77b))
- push version changes ([2cb4175](https://github.com/urmzd/embed-md/commit/2cb41759841d01eb6b97d7b5882d98ed03cfcb71))
- continue ([2ff169d](https://github.com/urmzd/embed-md/commit/2ff169da2147c9b9ed46d6b0d3687e0c76bd0dd1))
- ensure package is not released ([afe38de](https://github.com/urmzd/embed-md/commit/afe38deefb86c7d4467dc1dd630dd0d22432bd58))

### Contributors

- @urmzd

[Full Changelog](https://github.com/urmzd/embed-md/compare/v1.1.0...v1.2.0)

## 1.1.0 (2024-01-08)

### Features

- add release notes generator ([545b968](https://github.com/urmzd/embed-md/commit/545b968614005355c5d2f113362333db88a0256e))

### Bug Fixes

- assertion ([a35981e](https://github.com/urmzd/embed-md/commit/a35981ef2044ac7b262833daae6a95ecfdb60f27))
- add assertion for modified example.md file ([8d89f3a](https://github.com/urmzd/embed-md/commit/8d89f3a84c67b9cb1ee1dca81a3ecb07aa9a1c45))
- remove example update ([50fcff8](https://github.com/urmzd/embed-md/commit/50fcff8fead429be4f7e3c307db6e0beb11ad2eb))
- add working directory as a safe dir ([851fba6](https://github.com/urmzd/embed-md/commit/851fba62cc9b81c8bbb89e6a1bd30d6a2ce61e5b))
- example run ([8480812](https://github.com/urmzd/embed-md/commit/84808124ba7fe4d295eb432e3d991a95247588c5))
- add write permissions for contents and pull requests ([200b688](https://github.com/urmzd/embed-md/commit/200b6886489a65723cc59075a2d9f5c7cd8bfd96))
- update Dockerfile and entrypoint.sh ([1cd9cff](https://github.com/urmzd/embed-md/commit/1cd9cff512841fb863842c055754d55592bb191a))
- entrypoint command ([58b826e](https://github.com/urmzd/embed-md/commit/58b826e0f6fa9d305bdb1412d6ecd40c9b61bdad))
- ensure CD pipeline only runs on merge to main ([8981a23](https://github.com/urmzd/embed-md/commit/8981a232f7303a339ccc836b0e3513df99ec7cef))
- ensure semantic-release works ([6164371](https://github.com/urmzd/embed-md/commit/61643711cbfbc66707958b0f20db9c7792e123d2))

### Refactoring

- reduce load up logic ([d67342a](https://github.com/urmzd/embed-md/commit/d67342ab2359ae5a9df08e8560bf2687db0606c2))
- entrypoint.sh script ([a06d904](https://github.com/urmzd/embed-md/commit/a06d90401ed5c183858228fc405c06e2642146dc))
- Docker run command and update default commit author ([17de280](https://github.com/urmzd/embed-md/commit/17de2809ce40255cd9f0040dcd201a47d4fb4ea1))
- split action into steps ([252196e](https://github.com/urmzd/embed-md/commit/252196e8100b339a5ebca3805d776068b85d0362))

### Miscellaneous

- ensure image is pushed up ([199dd2c](https://github.com/urmzd/embed-md/commit/199dd2c3490463e829b491973fa536633df90bcd))
- assertion on changes ([1a7b0d1](https://github.com/urmzd/embed-md/commit/1a7b0d10e0524900e630c8fad281521e6658c1a4))
- add step to assert changes ([199d1fb](https://github.com/urmzd/embed-md/commit/199d1fbe1e1047b1b2363fdce36dc31d9ee77384))
- ensure version is escaped correctly ([2b02a56](https://github.com/urmzd/embed-md/commit/2b02a56f94f7eecb0eb5635cfae6cf308017ede6))
- remove reference to invalid file ([71d520c](https://github.com/urmzd/embed-md/commit/71d520c7cd07c3cdf912457f6c846de8aebe68e0))
- ensure VERSION is available ([d5a0a4e](https://github.com/urmzd/embed-md/commit/d5a0a4eae6bdeaeb1c2d5929d47fcb8fc3e4d9c2))
- ensure environment variables are set ([467da41](https://github.com/urmzd/embed-md/commit/467da415c28751109b1c11e76f2ae51c754fc7b2))
- ensure semantic-release is updated ([cfc54ce](https://github.com/urmzd/embed-md/commit/cfc54cef3bbe51e65d05d551154ca9d3b05a295f))
- ensure pipeline executes on push ([3c9b9b8](https://github.com/urmzd/embed-md/commit/3c9b9b8ced22d8fdc4aab059b269a13e22ad2f21))
- random ([75541f7](https://github.com/urmzd/embed-md/commit/75541f7e1934417193c3b15a1f26774fc4a89779))
- using public action ([f33939f](https://github.com/urmzd/embed-md/commit/f33939fbd5fcd382a663507b72961c5effaaef28))

### Contributors

- @urmzd
- @urmzd

[Full Changelog](https://github.com/urmzd/embed-md/compare/v1.0.2...v1.1.0)

## 1.0.2 (2023-04-19)

### Bug Fixes

- remove early fail ([65b58bb](https://github.com/urmzd/embed-md/commit/65b58bbe629fe3fc3fe88f23d9598933545bee5b))
- add workspace first ([447aa27](https://github.com/urmzd/embed-md/commit/447aa272258beb6507ed573cd400f8d0af9b95fb))
- fail early ([900c64e](https://github.com/urmzd/embed-md/commit/900c64e26e54cfebef674e113880ede999c82996))
- config ([8b75dd4](https://github.com/urmzd/embed-md/commit/8b75dd4abdccd7d3dcbc70f9542609f985871500))
- add directory globally ([93c4b50](https://github.com/urmzd/embed-md/commit/93c4b50b0d67ca02ee38c1788d963603eb7aefb4))
- push from workspace ([6e66804](https://github.com/urmzd/embed-md/commit/6e668044f667b6539687b8396455bf512defd5b0))
- cd to rootlevel ([16a71fa](https://github.com/urmzd/embed-md/commit/16a71fadba281efb00fcaf942c9c648e46d91c1d))
- ensure github workspace can be pushed from ([83a5833](https://github.com/urmzd/embed-md/commit/83a583301bc066fb85327a7701cd1e69f77cc22b))
- always push to current branch ([1e42c18](https://github.com/urmzd/embed-md/commit/1e42c18419da37ab09c9da8f31b560bfc1464a24))
- ensure current directory is considered safe ([ff405c3](https://github.com/urmzd/embed-md/commit/ff405c33b0c50e6e0d8a0ef98a482360ae22b369))
- ensure docker entrypoint exists ([4115955](https://github.com/urmzd/embed-md/commit/411595530a666796022d4c3b9eb2a1df198d9d72))

### Documentation

- credit embedme ([14ccfff](https://github.com/urmzd/embed-md/commit/14ccfff7c181772efb8544a4e6b8150adbec119f))

### Miscellaneous

- trigger on src mods ([c50d09b](https://github.com/urmzd/embed-md/commit/c50d09b778a69c8e37225d83987d195003b5a8b5))
- run on PR ([677f558](https://github.com/urmzd/embed-md/commit/677f558e22774a280b267dc506d6359747f7287e))
- embed example using self ([735f598](https://github.com/urmzd/embed-md/commit/735f5981ebef6390212c51cc14f569a96a76d789))
- run on pipeline changes ([5381d1c](https://github.com/urmzd/embed-md/commit/5381d1ccd5ff217de20b10fcb3b30eefe6e7a100))
- run test on every push ([ef53fb7](https://github.com/urmzd/embed-md/commit/ef53fb75478a9c1ef5e2f08c8b8083dcae01c5b6))
- prevent multiple jobs from starting ([7315c3d](https://github.com/urmzd/embed-md/commit/7315c3d163f7765f7957f6a85c82da02447eb633))

### Contributors

- @urmzd
- embed-md bot

[Full Changelog](https://github.com/urmzd/embed-md/compare/v1.0.1...v1.0.2)

## 1.0.1 (2022-12-08)

### Miscellaneous

- change example ([fe9d07a](https://github.com/urmzd/embed-md/commit/fe9d07aa2e58b195afe84c63c184e0825ebcc81e))

### Contributors

- @urmzd

[Full Changelog](https://github.com/urmzd/embed-md/compare/v1.0.0...v1.0.1)

## 1.0.0 (2022-12-05)

### Bug Fixes

- add branding ([eb5cd51](https://github.com/urmzd/embed-md/commit/eb5cd511b59ddc09772d370613e58922d32e892e))
- run workflow only on release ([7ff55c8](https://github.com/urmzd/embed-md/commit/7ff55c8d5e4c904b2ba4f3464b888b770648df75))
- ensure changes are pushed ([cc39f97](https://github.com/urmzd/embed-md/commit/cc39f9780927ae3eca15d2a43dd166a4688161b1))
- ensure repo is checked-out ([9e240d1](https://github.com/urmzd/embed-md/commit/9e240d1980c4bbce983785105d0d8cdeb63d076f))

### Documentation

- describe how to use action ([9c020d9](https://github.com/urmzd/embed-md/commit/9c020d931d61d97bf15f38a1d0bb8dfb152e1a1b))

### Miscellaneous

- embed example using self ([e0c600d](https://github.com/urmzd/embed-md/commit/e0c600dd44c8a0fea082a54cccc2e413ede56ba8))
- update name ([9c5aeca](https://github.com/urmzd/embed-md/commit/9c5aecab20a69ede4c740754ca25c5c9767d6815))
- self action ([2e75faf](https://github.com/urmzd/embed-md/commit/2e75faf069d229aea1edcd4a48fcbf19fefa7620))
- create release file ([cbe435e](https://github.com/urmzd/embed-md/commit/cbe435ef7fc6197768095d316801a746f5329ee0))
- update name ([7a515a4](https://github.com/urmzd/embed-md/commit/7a515a45613e55b7866e28446c666f42211c3a8c))
- update name ([9d83328](https://github.com/urmzd/embed-md/commit/9d83328adaccf978711d15786dbc43bd06e3818d))
- create metadata file ([718841b](https://github.com/urmzd/embed-md/commit/718841b3b000e8fe7c9cfd5aec6c5e17aaa082c3))

### Contributors

- @urmzd
- embed-md bot
