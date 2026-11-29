# Changelog

<!-- markdownlint-disable MD024 -->

## [4.1.6](https://github.com/eschaar/vstack/compare/4.1.5...4.1.6) (2026-11-29)


### Maintenance

* **ci:** bump the gha-patch-minor group with 2 updates ([92d2a54](https://github.com/eschaar/vstack/commit/92d2a5456a1d17bec876c8ee3bdd5374a0d900bb))
* **deps:** bump the pip-patch-minor group across 1 directory with 2 updates ([451bb6b](https://github.com/eschaar/vstack/commit/451bb6b7769f6ac885805242d352c872328f6d76))
* **deps:** bump types-pyyaml from 6.0.12.20261113 to 6.0.12.20261122 ([8c371e3](https://github.com/eschaar/vstack/commit/8c371e3ac0ad713a15e0acc698d090897eb95cdc))

## [4.1.5](https://github.com/eschaar/vstack/compare/4.1.4...4.1.5) (2026-11-22)


### Maintenance

* **ci:** bump the codeql-action group with 3 updates ([9272ae6](https://github.com/eschaar/vstack/commit/9272ae647353e88688b8af00aa4aa71322669c07))
* **ci:** bump the gha-patch-minor group across 1 directory with 3 updates ([7b579d2](https://github.com/eschaar/vstack/commit/7b579d272dfc2b9c00d34a5e4f851c484dc4c45b))
* **deps:** bump the pip-patch-minor group across 1 directory with 2 updates ([65beef1](https://github.com/eschaar/vstack/commit/65beef1003653aefa7f24c8b4f0f970ed105dd47))
* **deps:** bump types-pyyaml from 6.0.12.20261103 to 6.0.12.20261113 ([6e964e6](https://github.com/eschaar/vstack/commit/6e964e68886f6f04ee858c743470f11ed1d0660c))

## [4.1.4](https://github.com/eschaar/vstack/compare/4.1.3...4.1.4) (2026-11-15)


### Maintenance

* **ci:** bump commit-check/commit-check-action ([384e4ea](https://github.com/eschaar/vstack/commit/384e4ea1dfc5f5ac3990693e8767bdd4644d4d01))
* **ci:** bump the codeql-action group with 3 updates ([81aaad4](https://github.com/eschaar/vstack/commit/81aaad426980219371641ff202e9fe1c9ee81dc6))
* **deps:** bump the pip-patch-minor group across 1 directory with 2 updates ([f609927](https://github.com/eschaar/vstack/commit/f609927ed0fde307c45ff6ab8fcd1422b5a79532))

## [4.1.3](https://github.com/eschaar/vstack/compare/4.1.2...4.1.3) (2026-11-08)


### Fixes

* **ci:** align codeql-action versions and group dependabot updates ([5dcd852](https://github.com/eschaar/vstack/commit/5dcd852145e417867b997fc13320273339f823b5))


### Maintenance

* **ci:** bump github/codeql-action/autobuild ([657ee63](https://github.com/eschaar/vstack/commit/657ee63a8ea2df01e4096fffb088987936012c0f))
* **ci:** bump trufflesecurity/trufflehog ([d9e89fd](https://github.com/eschaar/vstack/commit/d9e89fdd12fc45d5b407534a552cd5aff222e806))
* **deps:** bump tox ([ddcd1d8](https://github.com/eschaar/vstack/commit/ddcd1d825f34e98291720b5c75cdab821d0ca220))
* **deps:** bump types-pyyaml from 6.0.12.20260906 to 6.0.12.20261103 ([1c645d7](https://github.com/eschaar/vstack/commit/1c645d70096ebc1ed736dd120e85c11c441984eb))

## [4.1.2](https://github.com/eschaar/vstack/compare/4.1.1...4.1.2) (2026-11-01)


### Maintenance

* **deps:** bump the pip-patch-minor group with 4 updates ([d3c6795](https://github.com/eschaar/vstack/commit/d3c6795753b62bd6836a84ae2d876f82cafdc879))

## [4.1.1](https://github.com/eschaar/vstack/compare/4.1.0...4.1.1) (2026-10-26)

### Maintenance

- **deps:** bump filelock from 3.29.4 to 4.2.1 ([#125](https://github.com/eschaar/vstack/issues/125)) ([34ed470](https://github.com/eschaar/vstack/commit/34ed470134a12155ad247c9990b3210589d2234d))
- **deps:** consolidate pending Python and Actions updates ([9dfecb1](https://github.com/eschaar/vstack/commit/9dfecb1ab76970e91282c422cdd96cdf9b26b664))

## [4.1.0](https://github.com/eschaar/vstack/compare/4.0.0...4.1.0) (2026-10-26)

### Features

- **workflow:** implement compact lightweight SDD guidance ([bf552b0](https://github.com/eschaar/vstack/commit/bf552b04778d8d09ddb414040cdb44845869d2d8))
- **workflow:** implement lightweight SDD and stabilize delivery workflows ([#121](https://github.com/eschaar/vstack/issues/121)) ([946a166](https://github.com/eschaar/vstack/commit/946a16676aab40cc21963575b11b2b7d7eb94037))

### Fixes

- **changedoc:** align product ownership with the canonical change path ([65d98a7](https://github.com/eschaar/vstack/commit/65d98a78528dfae63cec7a6ec93207f837080626))
- **manifest:** migrate legacy manifest location safely ([77c23a8](https://github.com/eschaar/vstack/commit/77c23a89274c76c0ec894bd42b9b88945f52087e))
- **manifest:** preserve legacy MD5 digests on upgrade ([2362b62](https://github.com/eschaar/vstack/commit/2362b62e891b08d6727af7e82da154ae7b440ed2))
- **manifest:** reject non-object JSON roots ([6dccbaa](https://github.com/eschaar/vstack/commit/6dccbaa1451e55bc7a3cb214bda3e9eeb764dc25))
- **performance:** isolate baseline benchmarks from user Git state ([5f1f56e](https://github.com/eschaar/vstack/commit/5f1f56e62f7ad3a4ffa6978be41b64e563ed37ca))
- **performance:** preserve component paths in baseline worktrees ([4882e84](https://github.com/eschaar/vstack/commit/4882e8495f39880c622dd2aad13c0a9179225a7c))
- **performance:** select native runners and report benchmark failures ([2da88f3](https://github.com/eschaar/vstack/commit/2da88f3da7595a060445b2cfc6febdaff314556b))
- **pr:** match push repository identity before reusing pull requests ([77386f4](https://github.com/eschaar/vstack/commit/77386f4e98ee003525e08ae30191a3596a428f81))
- **pr:** push approved changes before reusing an existing pull request ([7badbfc](https://github.com/eschaar/vstack/commit/7badbfc485f8f8d0a70bc4fe0901aeedee7f9841))
- **tester:** route operational reviews to verification skills ([89e8bca](https://github.com/eschaar/vstack/commit/89e8bcabfaef184e68f612ab423f8644caac172e))
- **workflow:** reject malformed stage entries ([397b3cf](https://github.com/eschaar/vstack/commit/397b3cf33359c4ff08a24bd6a7d869b22e3ca697))

### Documentation

- **workflow:** align baseline claims with the shipped delivery model ([a0c0093](https://github.com/eschaar/vstack/commit/a0c00939142b1062e2fd00dc66418f50da3331af))

### Maintenance

- **ci:** verify the built wheel install lifecycle before publication ([d7d37ff](https://github.com/eschaar/vstack/commit/d7d37ff26e55af81fdba754789ce4541af7ea3a4))

### Tests

- **workflow:** complete invalid-stage diagnostics coverage ([541ee64](https://github.com/eschaar/vstack/commit/541ee6489ae1b864d4597e3ffbdcd070c4147e30))

## [4.0.0](https://github.com/eschaar/vstack/compare/3.7.8...4.0.0) (2026-10-17)

### ⚠ BREAKING CHANGES

- **artifacts:** Remove prompt artifact selectors, vstack.prompts, PromptGenerator, and PROMPT_SCHEMA. Use the documented replacement skills and run vstack init to migrate managed prompts.

### Features

- **artifacts:** replace prompts with skills and migrate managed installs ([6bda5ce](https://github.com/eschaar/vstack/commit/6bda5ce79cff2c4c6f721b85abfd939c938234fa))
- **python:** support Python 3.15 and default to Python 3.14 ([47003f2](https://github.com/eschaar/vstack/commit/47003f279cb9965ec6bedc39f689d752d4664792))

### Fixes

- **migration:** preserve prompts until replacement skills fully resolve ([8837770](https://github.com/eschaar/vstack/commit/8837770c5761413bfd973c75f65f5a127d89c57e))
- **skills:** audit consumer project artifacts in workflow-check ([ca87b1c](https://github.com/eschaar/vstack/commit/ca87b1cce7493444e810885cb8ef084b51da9eb3))
- **skills:** keep vstack artifact audit repository-local ([878a4c7](https://github.com/eschaar/vstack/commit/878a4c788e9c78b9e45c16d2db5de74ca4168424))

### Maintenance

- **ci:** bump trufflehog to 3.97.4 ([555df84](https://github.com/eschaar/vstack/commit/555df8454b184adb3f67710d7b905971e50ddf52))
- **deps:** bump ruff mypy and tox development tools ([72b12a7](https://github.com/eschaar/vstack/commit/72b12a7e580c4188842af2a7d04f3d7e8bc505b1))
- **deps:** bump the pip-patch-minor group across 1 directory with 3 updates ([9eaffaf](https://github.com/eschaar/vstack/commit/9eaffaf900d8a7bfdf1193bd66fdf1076205c729))
- **deps:** bump types-pyyaml to 6.0.12.20260906 ([94675e2](https://github.com/eschaar/vstack/commit/94675e2abe7503c59d3738084a3644a784284906))
- **deps:** bump virtualenv to 21.7.13 ([8b8f158](https://github.com/eschaar/vstack/commit/8b8f158268cd2138c12ff8598d13607061a15a84))

## [3.7.8](https://github.com/eschaar/vstack/compare/3.7.7...3.7.8) (2026-09-10)

### Maintenance

- **ci:** bump trufflesecurity/trufflehog in the gha-patch-minor group ([5b14058](https://github.com/eschaar/vstack/commit/5b140589cf547c262884bfe1ab73103d37650548))
- **deps:** bump the pip-patch-minor group across 1 directory with 3 updates ([1df5724](https://github.com/eschaar/vstack/commit/1df572413a25b9015eae00fc0d7863425bb6c3d5))
- **deps:** bump types-pyyaml from 6.0.12.20260724 to 6.0.12.20260815 ([832a46d](https://github.com/eschaar/vstack/commit/832a46de7b40b45221bc895c7c9fd448723943dd))

## [3.7.7](https://github.com/eschaar/vstack/compare/3.7.6...3.7.7) (2026-08-16)

### Maintenance

- **ci:** bump trufflesecurity/trufflehog in the gha-patch-minor group ([a59614e](https://github.com/eschaar/vstack/commit/a59614e2c3cc33832dac635947a03df7442852f6))
- **deps:** bump the pip-patch-minor group across 1 directory with 3 updates ([e0b8b0e](https://github.com/eschaar/vstack/commit/e0b8b0e1ee157044246f8812fe213ec929324e21))

## [3.7.6](https://github.com/eschaar/vstack/compare/3.7.5...3.7.6) (2026-08-02)

### Maintenance

- **ci:** bump pypa/gh-action-pypi-publish in the gha-patch-minor group ([0278978](https://github.com/eschaar/vstack/commit/0278978a847ab6097af498a30a3398448fc1567a))

## [3.7.5](https://github.com/eschaar/vstack/compare/3.7.4...3.7.5) (2026-07-31)

### Fixes

- fix ruff format violations in refactor skill template Python code blocks ([745b0f9](https://github.com/eschaar/vstack/commit/745b0f96b167af7b9ce00925c3468f5f1e1dd77f))

### Maintenance

- **ci:** bump actions/setup-python from 6.3.0 to 7.0.0 ([55c518e](https://github.com/eschaar/vstack/commit/55c518efd489b8adba53392d318420b48ddf5ea1))
- **ci:** bump the gha-patch-minor group with 2 updates ([3efa7b4](https://github.com/eschaar/vstack/commit/3efa7b459144fc8e4005c0825a9406b48ae5ad6d))
- **deps:** bump the pip-patch-minor group across 1 directory with 3 updates ([9081f77](https://github.com/eschaar/vstack/commit/9081f77edf2c5dd03d2fc96ca23a9ebe5ab36921))
- **deps:** bump types-pyyaml from 6.0.12.20260518 to 6.0.12.20260724 ([5dfd73f](https://github.com/eschaar/vstack/commit/5dfd73f4e3ec65d2e7d8f14b8212e0bda4538133))

## [3.7.4](https://github.com/eschaar/vstack/compare/3.7.3...3.7.4) (2026-07-19)

### Maintenance

- **ci:** bump pypa/gh-action-pypi-publish in the gha-patch-minor group ([5d8b0ac](https://github.com/eschaar/vstack/commit/5d8b0ac456e1fd669d7e970753cf69efb2a9f37b))
- **deps:** bump the pip-patch-minor group with 3 updates ([74e2eb6](https://github.com/eschaar/vstack/commit/74e2eb687f6969b58eb6992b53e671537951a5a7))

## [3.7.3](https://github.com/eschaar/vstack/compare/3.7.2...3.7.3) (2026-07-13)

### Maintenance

- **ci:** bump trufflesecurity/trufflehog in the gha-patch-minor group ([ba145a3](https://github.com/eschaar/vstack/commit/ba145a3602478923d186d4673e88646ad7919e33))
- **deps:** bump the pip-patch-minor group with 3 updates ([5067fcb](https://github.com/eschaar/vstack/commit/5067fcb7cf7ba3422440c87397223b8e94a8cd95))

## [3.7.2](https://github.com/eschaar/vstack/compare/3.7.1...3.7.2) (2026-07-05)

### Maintenance

- **ci:** bump trufflesecurity/trufflehog in the gha-patch-minor group ([d1f7091](https://github.com/eschaar/vstack/commit/d1f70914d0254c33fa91f1eddb01ce9226e4c7c1))

## [3.7.1](https://github.com/eschaar/vstack/compare/3.7.0...3.7.1) (2026-06-29)

### Maintenance

- **ci:** bump actions/setup-python in the gha-patch-minor group ([8d4fae2](https://github.com/eschaar/vstack/commit/8d4fae2ccc540e5a7e5039d98d95133221462d13))

## [3.7.0](https://github.com/eschaar/vstack/compare/3.6.0...3.7.0) (2026-06-27)

### Features

- **agents:** add compact shared safety guardrails ([0d57aa0](https://github.com/eschaar/vstack/commit/0d57aa0417d3e9af08d2cacf1c378175ce4356e0))
- **artifacts:** convert reasoning to prompt type, add advise skill ([120e99b](https://github.com/eschaar/vstack/commit/120e99b1a6bf15d2fdfd00d9eb16f6f125c68351))
- **skills:** add changedoc, lazy, and simplify workflows ([a710d8e](https://github.com/eschaar/vstack/commit/a710d8e304bac16e85a3d8add68c22ab358d4a08))

### Documentation

- clarify vstack installation for downstream users ([5c238ad](https://github.com/eschaar/vstack/commit/5c238adb1fc7319aaee2f7179f86d29be4bc66e1))
- **roadmap:** add configurable skill output paths candidate ([85b767c](https://github.com/eschaar/vstack/commit/85b767cc448dba57bcd2bc700bca223a647478b6))
- **skills:** document changedoc ownership and usage ([9e87458](https://github.com/eschaar/vstack/commit/9e87458654688ae6d781e0ccddc8ad8751660885))

### Maintenance

- **generate:** sync installed artifacts after template updates ([99da10e](https://github.com/eschaar/vstack/commit/99da10ed62b238fdc6196dbc85b79b3d388fa682))

### Tests

- **artifacts:** sync planner and product golden fixtures ([8682a87](https://github.com/eschaar/vstack/commit/8682a878fc91fdcb0a62b7e2cb836151841d9a32))

## [3.6.0](https://github.com/eschaar/vstack/compare/3.5.2...3.6.0) (2026-06-21)

### Features

- **init:** add safe obsolete prune flow and stabilize hook checksum output ([34818b0](https://github.com/eschaar/vstack/commit/34818b075f634d149004876d5a01d5ee18e8f36b))
- **planner:** add ask/explore quick-review workflow ([416fa8b](https://github.com/eschaar/vstack/commit/416fa8b2f22e2c4ca109a794cc69e5a07329382d))
- **planner:** add collaborative plan orchestration state ([f6d45c6](https://github.com/eschaar/vstack/commit/f6d45c6e4367a770b6ec582dd070e89f0cd31dd1))
- **skills:** add ask skill and upgrade explore workflow ([6525ba7](https://github.com/eschaar/vstack/commit/6525ba7f0d9b5cd4e20aa8236d3a5d6539b1c7fd))

### Fixes

- **artifacts:** sync generated artifacts and fixtures ([cda0b4c](https://github.com/eschaar/vstack/commit/cda0b4c1d301889c19d6514e9db1b8eca42e1ef2))

### Refactoring

- **prompt:** rename code-review prompt to quick-review ([7d753d8](https://github.com/eschaar/vstack/commit/7d753d8e257f5166d460728679ce527733c5d879))
- **templates:** trim prompt/instruction text and regenerate install artifacts ([89cad70](https://github.com/eschaar/vstack/commit/89cad709940c5f1a24766ac521f1b0a596cfa2cc))

### Documentation

- **roadmap:** refresh status for skills, DAG, prompts, and global scope ([f8db002](https://github.com/eschaar/vstack/commit/f8db002979e01d4d33a1f063a3ad71aed77d20a5))

### Maintenance

- **agents:** drop pinned model defaults ([1c04e07](https://github.com/eschaar/vstack/commit/1c04e074ab5c11beff0cf761c2a5f508b7be8b1c))
- **ci:** bump actions/checkout from 6.0.3 to 7.0.0 ([cf84ed6](https://github.com/eschaar/vstack/commit/cf84ed6446a42ce745d5d4a3bb9c4f0e12641919))
- **ci:** bump actions/checkout from 6.0.3 to 7.0.0 ([#78](https://github.com/eschaar/vstack/issues/78)) ([2dc3233](https://github.com/eschaar/vstack/commit/2dc3233453c475de73c9e6bf4289fb79dc010e48))
- **ci:** bump trufflesecurity/trufflehog from 3.95.5 to 3.95.6 in the gha-patch-minor group ([#77](https://github.com/eschaar/vstack/issues/77)) ([d4481f7](https://github.com/eschaar/vstack/commit/d4481f72f4eb21381d9d2175e9ad42b5c25d8bd9))
- **ci:** bump trufflesecurity/trufflehog in the gha-patch-minor group ([bc486cf](https://github.com/eschaar/vstack/commit/bc486cf36e6e189872797a51ef711ff85e1efe1d))
- **deps:** bump pytest from 9.1.0 to 9.1.1 in the pip-patch-minor group across 1 directory ([#80](https://github.com/eschaar/vstack/issues/80)) ([02991c1](https://github.com/eschaar/vstack/commit/02991c1156d5dac2f167603b02d1351b53cce931))
- **deps:** bump pytest in the pip-patch-minor group across 1 directory ([b05cd26](https://github.com/eschaar/vstack/commit/b05cd2637997feec210f1ff94807b1a3af548b34))
- **deps:** consistent pyyaml version ([1d47155](https://github.com/eschaar/vstack/commit/1d47155a4eccbd01e8f7c1ebd582a75e12c498bd))
- **deps:** update locked dev dependencies ([242c62b](https://github.com/eschaar/vstack/commit/242c62b2286c89fec3514f14bc8087b0153e1e00))
- **docs:** classify prompt scope and generalize space-setup wording ([0ed162e](https://github.com/eschaar/vstack/commit/0ed162ed19c41eba663ab07da7529a407ebad619))
- **docs:** updated the roadmap ([d0e22d5](https://github.com/eschaar/vstack/commit/d0e22d54cf1dddc2a81ea210fd14d085e1d0f0ad))
- **prompt:** add quick-review generated artifact ([9ac44d8](https://github.com/eschaar/vstack/commit/9ac44d8864b7925ae26c82c7bc9930baec9acfc7))
- **prompts:** drop pinned model defaults ([5d7a9cb](https://github.com/eschaar/vstack/commit/5d7a9cb445c6efeddcb53f0d06195a153f38755b))

### Tests

- **fixtures:** align golden expectations after template and prompt updates ([e9993d2](https://github.com/eschaar/vstack/commit/e9993d21b35c8acd011a39425e78056562f3c87b))

## [3.5.2](https://github.com/eschaar/vstack/compare/3.5.1...3.5.2) (2026-06-09)

### Maintenance

- **ci:** bump the gha-patch-minor group with 2 updates ([#73](https://github.com/eschaar/vstack/issues/73)) ([7c322ec](https://github.com/eschaar/vstack/commit/7c322ec62c4d75f453f415b8e1603ff6e8385ed9))
- **deps:** bump the pip-patch-minor group with 2 updates ([#72](https://github.com/eschaar/vstack/issues/72)) ([45801fe](https://github.com/eschaar/vstack/commit/45801fe7192ab90032ddfec99e2e7c3dd679096e))

## [3.5.1](https://github.com/eschaar/vstack/compare/3.5.0...3.5.1) (2026-06-02)

### Fixes

- **ci:** fix Homebrew token action for publish workflow ([#69](https://github.com/eschaar/vstack/issues/69)) ([f2bd2b1](https://github.com/eschaar/vstack/commit/f2bd2b1e0ee4a7d21b4c73e1bc1971caee7ea474))

## [3.5.0](https://github.com/eschaar/vstack/compare/3.4.2...3.5.0) (2026-06-02)

### Features

- add Homebrew distribution channel for vstack ([#66](https://github.com/eschaar/vstack/issues/66)) ([6939f31](https://github.com/eschaar/vstack/commit/6939f31e5f9c09492bcd0532dd7626823e8e0f7a))

### Fixes

- **ci:** harden Homebrew publish workflow auth and environment separation ([#68](https://github.com/eschaar/vstack/issues/68)) ([3651714](https://github.com/eschaar/vstack/commit/3651714997f6b6c3988f974c8985ec6a6fd0d463))

## [3.5.0](https://github.com/eschaar/vstack/compare/3.4.2...3.5.0) (2026-06-02)

### Features

- **ci:** add homebrew private tap publish job ([feature/publish_in_homebrew](https://github.com/eschaar/vstack/tree/feature/publish_in_homebrew))

### Documentation

- **architecture:** add ADR-030 and homebrew distribution plan
- **cicd:** extend workflow table and sequence diagram with homebrew tap stage
- **design:** update workflow.md publish.yml description
- **product:** add FR-8 homebrew distribution requirement; align roadmap

### Tests

- **ci:** add publish workflow contract tests for homebrew job

## [3.4.2](https://github.com/eschaar/vstack/compare/3.4.1...3.4.2) (2026-05-28)

### Maintenance

- **ci:** handle disabled auto-merge gracefully ([ac91e78](https://github.com/eschaar/vstack/commit/ac91e780f1e6e9c0746683f186a47716a8c8ca12))
- **ci:** updated dependencies ([576d27d](https://github.com/eschaar/vstack/commit/576d27db9e296da685c3849347453de2e0a13a03))

## [3.4.1](https://github.com/eschaar/vstack/compare/3.4.0...3.4.1) (2026-05-19)

### Maintenance

- **ci:** bump actions/create-github-app-token ([351e2cb](https://github.com/eschaar/vstack/commit/351e2cb1c312b4a5406bbf698e73ed0b81ee1137))
- **ci:** bump actions/github-script ([e17ddb0](https://github.com/eschaar/vstack/commit/e17ddb0a5b5d75b6c59580b6f50c254964774a5d))
- **ci:** bump googleapis/release-please-action ([805e319](https://github.com/eschaar/vstack/commit/805e3194eec77c83a6dc6c2ab7572f3e8fbeb293))

## [3.4.0](https://github.com/eschaar/vstack/compare/3.3.0...3.4.0) (2026-05-14)

### Features

- **workflow:** improve planner routing and stabilize artifact generation ([0cf4bd2](https://github.com/eschaar/vstack/commit/0cf4bd2db4e62774d958363cd3b3c9c89a24d666))

### Fixes

- **ci:** ignore vstack metadata version-only drift in verify guard ([41bac6f](https://github.com/eschaar/vstack/commit/41bac6f87dd5c54abda580dfad2d5c1e523a877f))
- **docs:** align examples and pytest temp path guidance ([7d26d52](https://github.com/eschaar/vstack/commit/7d26d5219f08368d8f62990cc999c143ad7c5e55))

### Maintenance

- **ci:** bump trufflesecurity/trufflehog ([722d74e](https://github.com/eschaar/vstack/commit/722d74eacf73e1bd4f193beccf74ada8858b6b5f))

## [3.3.0](https://github.com/eschaar/vstack/compare/3.2.0...3.3.0) (2026-05-12)

### Features

- **agents:** add parallel delegation policy to all role prompts ([8aaf8c7](https://github.com/eschaar/vstack/commit/8aaf8c7a586aca572f914d26209c4d2bf6321366))
- **config:** add depends_on to default workflow stages ([e5b7cf1](https://github.com/eschaar/vstack/commit/e5b7cf1c8d0c2301b3aafdbcea2260d942a590ae))
- **planner:** add depends_on DAG execution model ([bedae77](https://github.com/eschaar/vstack/commit/bedae7752e8b4220dbbaf9b79ddf4c1661c9fcab))
- **workflow:** add DAG dependency support ([ccfcb35](https://github.com/eschaar/vstack/commit/ccfcb354e66253aaa9455618d20b4c232851fe51))
- **workflow:** validate stage graph and detect cycles ([165dab4](https://github.com/eschaar/vstack/commit/165dab4f2eeb8595b79eadc41cc1f443a2f929ff))

### Fixes

- **cli:** reject malformed workflow depends_on ([3b23981](https://github.com/eschaar/vstack/commit/3b239812c3074669c2a3d641e70952d35a470aea))
- **cli:** tighten workflow dependency validation ([9aec187](https://github.com/eschaar/vstack/commit/9aec187af621a55e50c4cbb62c56b2d16f97536f))
- **version:** add nearest-tag fallback for dev checkouts ([5971ad0](https://github.com/eschaar/vstack/commit/5971ad0600f26326d235745766582a49c3c81d9e))

### Documentation

- add depends_on DAG section and planner entry-point guidance ([25c37d8](https://github.com/eschaar/vstack/commit/25c37d890aa68cdc5518768a0c07af33e4f81b9d))
- **maintenance:** normalize markdown list formatting ([1d0b5e3](https://github.com/eschaar/vstack/commit/1d0b5e3f55c0400518080fe79f85d6e9c7225dbd))
- **product:** align roadmap and workflow docs ([d4346cd](https://github.com/eschaar/vstack/commit/d4346cd2cc84629dcd30442897f778ef43f85cc8))
- **readme:** add agentic runbook and parallel troubleshooting ([d51a1d3](https://github.com/eschaar/vstack/commit/d51a1d32ac8aeb9c430db85716980a17e35facaf))
- **roadmap:** defer multi-IDE support behind VS Code stability ([1fd26a3](https://github.com/eschaar/vstack/commit/1fd26a304365cc38394e9bf1520c4c69ac6b1c8b))
- **roadmap:** reorder roadmap chronologically by release tag ([1236d38](https://github.com/eschaar/vstack/commit/1236d385d4b83bfbbe542b9e37c1d44331b55fbd))
- **workflow:** document DAG and multi-agentic model ([4c3e947](https://github.com/eschaar/vstack/commit/4c3e947280f57432ba248fce84c8e0e595d7f244))

### Maintenance

- **artifacts:** refresh generated metadata for vstack 3.2.0 ([d728977](https://github.com/eschaar/vstack/commit/d7289771d8753be4c9c673e04aa8a94bd4f441cf))

## [3.2.0](https://github.com/eschaar/vstack/compare/3.1.1...3.2.0) (2026-05-12)

### Features

- **config:** migrate items keys and stabilize workflow defaults ([0b77f68](https://github.com/eschaar/vstack/commit/0b77f68ff4940b9be44b9c901dceb83eb3bc154c))
- **hooks:** add configurable baseline ([951c9c1](https://github.com/eschaar/vstack/commit/951c9c12e5d3afcb1ddca34a1c01f4c98297ce48))
- **hooks:** add hooks ADR, design, and multi-template baseline ([2d46ac2](https://github.com/eschaar/vstack/commit/2d46ac21fed9b623915050356703d0336a89470f))

### Fixes

- **hooks:** decouple retention and harden ci automation ([375698f](https://github.com/eschaar/vstack/commit/375698fc2f658bd8f88c4a96b60b790d8b52cc55))

### Maintenance

- **artifacts:** regenerate installed github artifacts ([f5c44dd](https://github.com/eschaar/vstack/commit/f5c44dd9578f5942adf64fd4753df8c11f5b3b72))
- **deps:** bump mypy and types-pyyaml ([2f2e459](https://github.com/eschaar/vstack/commit/2f2e459c538df3bfcb12218dbe859708dbc5498e))
- **deps:** refresh dependency and action baselines ([2e5f0c0](https://github.com/eschaar/vstack/commit/2e5f0c046d3f52d17c01e5d13413470693470b6c))
- **deps:** refresh poetry lockfile ([e182195](https://github.com/eschaar/vstack/commit/e1821957e88787a289effafaf18b7946205ccc32))
- **gitignore:** drop legacy tmp-test-home ignore ([b031408](https://github.com/eschaar/vstack/commit/b03140808569e221cdd69325b801aa97cfcf7fb5))
- **gitignore:** ignore local tmp test home ([4ef0cdf](https://github.com/eschaar/vstack/commit/4ef0cdf6e909a72889a1c1463faf6154ec6b2c2d))
- regenerate generated artifacts ([aa206ba](https://github.com/eschaar/vstack/commit/aa206ba1ead62e34b72f523971fe08f51ffe3b1e))

## [3.1.1](https://github.com/eschaar/vstack/compare/3.1.0...3.1.1) (2026-05-10)

### Fixes

- **ci:** install wheel dependencies in publish smoke test ([8fa6502](https://github.com/eschaar/vstack/commit/8fa6502609184075cd2771e724ff3e7758b3a1df))

## [3.1.0](https://github.com/eschaar/vstack/compare/3.0.0...3.1.0) (2026-05-09)

### Features

- **agents:** add missing execute/web tools to product, architect, designer, release ([6ac17de](https://github.com/eschaar/vstack/commit/6ac17de8e7a747b0406d6abc743ae7b9ee3680f8))
- **agents:** restructure config to defaults block; add baseline artifact flag ([86e1cf6](https://github.com/eschaar/vstack/commit/86e1cf65c9cbe89d8321a1fc9694965e8e1dee16))
- **parser:** replace hand-rolled YAML parser with PyYAML ([17de97d](https://github.com/eschaar/vstack/commit/17de97d418030983971f23479b30624e7cce7d0c))
- **parser:** support nested block YAML in object-list items ([a5f2df0](https://github.com/eschaar/vstack/commit/a5f2df00f0b8cc78a513efcf9ed5fae85dda3893))
- **skills:** add allowed-tools field to SKILL_SCHEMA and all 44 skill configs ([aa02d46](https://github.com/eschaar/vstack/commit/aa02d464dcd5f36ed1aa88c29c2a8474ca6d4bbe))
- **workflow:** add workflow contract schema to .vstack/config.yaml ([acc859f](https://github.com/eschaar/vstack/commit/acc859f8eb0c0de4d698cdebdab642c65364ebc1))

### Fixes

- **agents:** restore \_resolve_handoffs fallback; fix None guard in migrate ([8f2dbaf](https://github.com/eschaar/vstack/commit/8f2dbafe161814a903551f28e47afbe1cc77f303))
- **ci:** add FORCE_JAVASCRIPT_ACTIONS_TO_NODE24 to all workflows; fix security.yml env ([b2e6ccd](https://github.com/eschaar/vstack/commit/b2e6ccd3c73e0cf984d27cb7439b0ac9fc349540))
- **frontmatter:** restore [@staticmethod](https://github.com/staticmethod) on FrontmatterParser; fix dict/list serialization ([8711e3e](https://github.com/eschaar/vstack/commit/8711e3e7d3a32117c024bd5dbdc2fc8ed9723d58))
- **manifest:** re-export removed helpers as deprecated shims ([d4face3](https://github.com/eschaar/vstack/commit/d4face3a9608dd84aacd8b4981adff65467f0c1a))
- **review:** remove dead str-fallback in \_extract_defaults; sync docs with pyyaml dep ([993c2fc](https://github.com/eschaar/vstack/commit/993c2fce69fdf57bdbe407ff2104e09c997cd4a6))

### Refactoring

- OOP cleanup — instance methods, inline registry, extracted utils ([2d13679](https://github.com/eschaar/vstack/commit/2d13679b770fed5ed8488184ef1a8e1eae180ac9))

### Documentation

- add install and upgrade guide with quickstart and quick upgrade paths ([39ea7f1](https://github.com/eschaar/vstack/commit/39ea7f13ce41d42634b12426d97211cdc269c9f1))
- **adr:** add ADR-023 and ADR-024; supersede ADR-004; update overview ([bf199f2](https://github.com/eschaar/vstack/commit/bf199f222a2360d4d63b18b863d9938c9cc0a127))
- **adr:** align ADR-023 schema; mark ADR-026 shipped; update migrations README ([ce5fcda](https://github.com/eschaar/vstack/commit/ce5fcda2da8ba7ccffa323e56d2ed94ab5a82841))
- correct runtime dependency badge and text — PyYAML is required ([27d60e3](https://github.com/eschaar/vstack/commit/27d60e3701c387d76c11ed42350bf00cc606709b))
- **roadmap:** correct orchestrated pipeline status from in-progress to candidate ([51a4780](https://github.com/eschaar/vstack/commit/51a4780d4d775a9ea8b2d22b2f16757234e85591))
- **roadmap:** mark workflow contract source-of-truth as shipped ([e57755b](https://github.com/eschaar/vstack/commit/e57755b6751e0879f31ce3e0932b5c3c108411d4))

### Maintenance

- **docs:** apply mdformat to adr-026 and migrations readme ([55ed664](https://github.com/eschaar/vstack/commit/55ed66415d29f621e8d2a662cc1fde880966dbdf))
- expand PyPI keywords and classifiers for discoverability ([a2bcd7e](https://github.com/eschaar/vstack/commit/a2bcd7e279284e91046b90027de8903e3ca0f9bb))
- **install:** regenerate artifacts after agent and skill tool config changes ([f4c62f4](https://github.com/eschaar/vstack/commit/f4c62f4955fad34a600408effaed60ccf0a7d646))
- **install:** regenerate artifacts with quoted wildcard agents ([b1b2024](https://github.com/eschaar/vstack/commit/b1b20249329f7ad067ef91f30238090bf67317a6))
- **install:** regenerate artifacts; update manifest and changelog formatting ([d1c2cf2](https://github.com/eschaar/vstack/commit/d1c2cf215b65c90a948e5bfee83c249a0f106782))
- **install:** regenerate skills artifacts and manifest ([d5c2a6e](https://github.com/eschaar/vstack/commit/d5c2a6e5c27b87ebee883a64c1b5ad8e68bc1a2c))
- regenerate poetry.lock after adding pyyaml runtime dependency ([f34b181](https://github.com/eschaar/vstack/commit/f34b1818f9fc161bc5fa05ba740c3eee61e9fa79))

## [3.0.0](https://github.com/eschaar/vstack/compare/2.2.0...3.0.0) (2026-05-06)

### ⚠ BREAKING CHANGES

- **manifest:** vstack.json moves from .github/vstack.json to .vstack/vstack.json; run `vstack manifest upgrade` to migrate existing projects

### Features

- **agents:** generate artifacts section from config.yaml ([b47f410](https://github.com/eschaar/vstack/commit/b47f4108f2c6165f0f2d37913774fd46061af65c))
- **config:** implement exclude filter in .vstack/config.yaml ([036b9ae](https://github.com/eschaar/vstack/commit/036b9ae51d322da0aa27ef2056a06ee011792480))
- **config:** support artifacts_root override in .vstack/config.yaml ([2a7de61](https://github.com/eschaar/vstack/commit/2a7de61df40317109a80f0857ddc3106d84192f2))
- **install:** write .vstack/.gitignore on every install ([526c6c7](https://github.com/eschaar/vstack/commit/526c6c7dfdecb233eed3e057b6b02c5842c1ef16))
- **manifest:** move install manifest from .github to .vstack ([3a11063](https://github.com/eschaar/vstack/commit/3a11063f537bc307e70675d94421029791d30ad3))
- **workflow:** update skill templates, ADRs, and agent configs for genericity ([db0b2f1](https://github.com/eschaar/vstack/commit/db0b2f124019464140545f7a1c2eeeda3388c3cf))

### Fixes

- **exclude:** raise ValueError when agents excluded; add ADR-021/022 to overview ([3298340](https://github.com/eschaar/vstack/commit/3298340b4f5af7ac4d82b3f13a5b36f8cd2a502a))
- **review:** address PR review comments ([771ab31](https://github.com/eschaar/vstack/commit/771ab31dff70178cde83d27edfb0145e9ff7ff66))

### Refactoring

- **config:** rename artifacts_root to artifacts.root in config.yaml ([e9c14b4](https://github.com/eschaar/vstack/commit/e9c14b449fe7179333e96eca7fccf8165a9440a0))

### Documentation

- ADR-022 selective exclude filter ([56771d3](https://github.com/eschaar/vstack/commit/56771d3d50bafada8751f790b442026a05e4d513))
- **agents:** update artifacts schema docs to reflect dir/ARTIFACTS_DOCS_ROOT design ([a408468](https://github.com/eschaar/vstack/commit/a4084684e7449ce55f569d11d0dccbd535f2f141))
- document exclude filter, install vs init flow, and config.yaml schema ([3296020](https://github.com/eschaar/vstack/commit/3296020229a950ce6932a5a8322e9e81959587f7))
- **readme:** add no-target variants for install and init to CLI table ([9c06f5a](https://github.com/eschaar/vstack/commit/9c06f5ab10e79eab5bd110cf9bdf756ba617257f))
- rename Option A/B to direct execution / orchestrated pipeline in ADRs 017, 018, 020, 021, 022 ([56771d3](https://github.com/eschaar/vstack/commit/56771d3d50bafada8751f790b442026a05e4d513))
- **roadmap:** rationalise candidate items and restructure roadmap ([831e3e0](https://github.com/eschaar/vstack/commit/831e3e02f87d61c279d62ad5726474fb06217f59))
- **roadmap:** record install target override as not planned ([168f499](https://github.com/eschaar/vstack/commit/168f499c9081b6b4620683c4d5c8c611f1e3634e))
- split roadmap row into selective install (shipped) and template overlays (candidate) ([56771d3](https://github.com/eschaar/vstack/commit/56771d3d50bafada8751f790b442026a05e4d513))

### Maintenance

- **cleanup:** remove stale .github/vstack.json and add missing init command ([99ded6b](https://github.com/eschaar/vstack/commit/99ded6b428a661a184b73d592da0df27dfd5f9ee))
- **install:** regenerate artifacts and populate manifest ([56771d3](https://github.com/eschaar/vstack/commit/56771d3d50bafada8751f790b442026a05e4d513))
- **lint:** disable MD012 for release-please CHANGELOG double blank lines ([5044cd7](https://github.com/eschaar/vstack/commit/5044cd73e248be3a0dc53a50adde3e39ec968f55))
- **release:** add v3.0.0 release notes and mark roadmap rows as shipped ([55bfb69](https://github.com/eschaar/vstack/commit/55bfb6956758b3f4703905d4e337ce20f2a64cd1))
- **release:** update reports, finalise v3.0.0 release notes for 2026-05-06 ([ad641f0](https://github.com/eschaar/vstack/commit/ad641f091324a1f9428e0cace67dca61acd41ce1))

## [2.2.0](https://github.com/eschaar/vstack/compare/2.1.0...2.2.0) (2026-05-02)

### Features

- **instructions:** add markdown authoring conventions instruction ([b4cf606](https://github.com/eschaar/vstack/commit/b4cf606ded0fc0cdd367d01a385be237803ebdd0))
- **instructions:** add security policy instruction ([612d37f](https://github.com/eschaar/vstack/commit/612d37f06efdccc776f75421de6fa96a585136c3))
- **instructions:** add terraform and terragrunt coding conventions ([6b82d4b](https://github.com/eschaar/vstack/commit/6b82d4b7576828a9ad85c4de980a324332de700d))
- **instructions:** add typescript and java coding conventions ([62f99b3](https://github.com/eschaar/vstack/commit/62f99b3ee25696688932fc76f365a09d02143375))
- **instructions:** add universal testing conventions instruction ([ec12899](https://github.com/eschaar/vstack/commit/ec128999616a562467b1930f10540dd35bc31e82))
- **prompts:** add api-design-review, dependency-audit; improve existing prompts ([e4630b7](https://github.com/eschaar/vstack/commit/e4630b7b0fadfb49bc1aed423d9369d8c5f74972))
- **prompts:** add architecture-risk, incident-timeline, migration-safety, release-readiness prompts ([7823539](https://github.com/eschaar/vstack/commit/7823539170e9c2299a657711818018de170a812d))
- **skills:** add conventional-commit skill ([cba3f84](https://github.com/eschaar/vstack/commit/cba3f84ac60c8de1b8594ddee4c1cce44bce20ca))
- **skills:** add gdpr, terraform, terragrunt, cloudformation, and aws-cli skills ([8b9e0eb](https://github.com/eschaar/vstack/commit/8b9e0eb7c327401f766c888154940b04461c94ba))
- **skills:** add gh-issues, codeql, dependabot, and secret-scan skills ([1909578](https://github.com/eschaar/vstack/commit/190957835a78c1999944c058c8f441bbfb009bcf))
- **skills:** add gh-release skill with hardened gh release workflow ([bcac399](https://github.com/eschaar/vstack/commit/bcac399b226e5765b9d065407af9111515aaf07e))
- **skills:** add k8s, helm, and rancher skills and instructions ([169005a](https://github.com/eschaar/vstack/commit/169005a42748dfaf93bcdf6b4a8b476de64db1f7))
- **skills:** add threat-model skill and optimize template token usage ([057168c](https://github.com/eschaar/vstack/commit/057168c33e414376b0c2fff9d76542b12ce8d477))
- **skills:** audit and harden all skill templates ([ff968ff](https://github.com/eschaar/vstack/commit/ff968ffefde28ff649d4bbb3a84e45db42668d0a))

### Refactoring

- **agents:** enforce canonical template structure ([8c54d8a](https://github.com/eschaar/vstack/commit/8c54d8a9f122f7fdea5458d467598ba83d247bd4))
- **skills:** make pr and release-notes skills generic; add ADR-018 skill-agent boundary ([b0b8956](https://github.com/eschaar/vstack/commit/b0b895684dbdbae271138c09bbe602f897d50d94))
- **skills:** optimise 7 new skills for token efficiency ([6fe6ed2](https://github.com/eschaar/vstack/commit/6fe6ed276ab49bbdc1a66a72d9d4709b0be342fb))
- **templates:** migrate template versions to YYYYMMDDNNN ([5cd239f](https://github.com/eschaar/vstack/commit/5cd239f30cb1bdf999480297fc0cc197474dde20))

### Documentation

- **design:** update skills and instructions tables; add new skills to agent mappings ([0947bc7](https://github.com/eschaar/vstack/commit/0947bc7fa97b2b567bd50fb4bbb491b8ce73b57e))
- **instructions:** add instruction catalog to design doc and README ([f9889ff](https://github.com/eschaar/vstack/commit/f9889ff0dfa3a66f95a4b13a1d9589f7907e8410))
- **product:** expand copilot roadmap and customization strategy ([de2a364](https://github.com/eschaar/vstack/commit/de2a364f8e3faad33956f6f5e55c350f05f9733d))
- **skills:** add official documentation references to all tool-specific skills and instructions ([7fb7b3e](https://github.com/eschaar/vstack/commit/7fb7b3edd032fc4a32a6c7064021adfad6962991))

### Maintenance

- **review:** quote applyTo glob in generated frontmatter; add test/tests commit types ([aa579ba](https://github.com/eschaar/vstack/commit/aa579bab74745cdfc1c8e33931a0a851ccfbe851))
- **templates:** bump code-review, architecture-risk, release-readiness prompt versions to 0.1.1 ([0d1da60](https://github.com/eschaar/vstack/commit/0d1da60e9f6ef1602345ee333dc05c6e4bcc8e55))
- **templates:** bump pr and release-notes skill versions to 1.1.0 ([e4f0923](https://github.com/eschaar/vstack/commit/e4f09231b594153c4f1508cf9544652b002108c5))

### Tests

- **agents:** fold artifacts-section order into canonical lint rule ([a435bc5](https://github.com/eschaar/vstack/commit/a435bc5419cb4ece9257d14697b917bcd6d3b8fa))
- **frontmatter:** add regression tests for applyTo quoting and version comparison ([20943e9](https://github.com/eschaar/vstack/commit/20943e97be459e7d3ac16870409aad9522f95992))

## [2.1.0](https://github.com/eschaar/vstack/compare/2.0.4...2.1.0) (2026-05-02)

### Features

- **cli:** add dry-run install with type/name selector summary and conflict resolution hints ([c783552](https://github.com/eschaar/vstack/commit/c7835526eddabea99b0642acf645ec14d2518eae))

### Fixes

- **ci:** use job-scoped PyPI fallback token checks ([267417a](https://github.com/eschaar/vstack/commit/267417a2fd6899d9d3c4ecd7bbdfab5ba602d84f))
- **cli:** align dry-run summary guidance and tests ([c11b67d](https://github.com/eschaar/vstack/commit/c11b67d53da9e9b706b187278f88ad9d87fcad93))

### Maintenance

- **ci:** add trusted publishing fallback and publish concurrency group ([ef4702d](https://github.com/eschaar/vstack/commit/ef4702d04839aa1f16c4343f8e27b517c90508f2))
- **deps:** bump cachetools to 7.1.0 and tox to 4.53.1 ([5d60804](https://github.com/eschaar/vstack/commit/5d60804b72d111ca7444e79b233aa57325c08754))
- **docs:** add Development Commands and CLI Architecture to copilot-instructions ([5bf4c24](https://github.com/eschaar/vstack/commit/5bf4c244df64f2adacf9a020e76828423222baab))
- **docs:** add first-install dry-run workflow and preserved-file conflict resolution ([fa8ef18](https://github.com/eschaar/vstack/commit/fa8ef18230c5f43c0c4439e5c74cb15839c8fc04))
- **docs:** fix BaseCommand signature, model type, role assignments, and contributor workflow ([45a19be](https://github.com/eschaar/vstack/commit/45a19be8f17459a158915bfda8a6d9508af16b7c))
- **docs:** fix maintainer role, stale paths, gate count, and tool names in ADRs 001-012 ([dcf596a](https://github.com/eschaar/vstack/commit/dcf596a2b145c1ae31e7c3a326edd5fae728f11a))

## [2.0.4](https://github.com/eschaar/vstack/compare/2.0.3...2.0.4) (2026-04-28)

### Fixes

- **ci:** allow release manifest ahead of latest tag ([6e049b9](https://github.com/eschaar/vstack/commit/6e049b94f2dce202cc1805a1299e8c9df9c52d8b))

### Documentation

- **release:** restore release-please style for 2.0.x ([98d8ee1](https://github.com/eschaar/vstack/commit/98d8ee1c3e6680ab16fa07b7781bbec8db71ae3c))

### Maintenance

- **ci:** bump automerge action dependencies ([db701d5](https://github.com/eschaar/vstack/commit/db701d5cf6ba3a370c2eb8333c49ed63176872bb))
- **ci:** tune dependabot automerge policy ([ca6155c](https://github.com/eschaar/vstack/commit/ca6155c2f117c3e9a8ebf43d7f7a926e6dce264f))
- **ci:** use app client id for release token generation ([4198797](https://github.com/eschaar/vstack/commit/41987971d521dbf8f257863b155de6c3503a6d65))
- **deps:** tune dependabot cadence and PR limits ([c3fe474](https://github.com/eschaar/vstack/commit/c3fe47498b84ecfc44c3ccd39b9c81215f00e47c))

## [2.0.3](https://github.com/eschaar/vstack/compare/2.0.2...2.0.3) (2026-04-28)

### Maintenance

- **ci:** harden release workflows and normalize changelog ([5a38709](https://github.com/eschaar/vstack/commit/5a387091dcea8dc7545bda5430fd02aee88ac0af))
- **ci:** restructure pipeline with release-please and GitHub App token ([8c06090](https://github.com/eschaar/vstack/commit/8c060906ae7d8a662ff1e772fa531484eafb1067))
- **ci:** restructure pipeline with release-please and GitHub App token ([#30](https://github.com/eschaar/vstack/issues/30)) ([0008127](https://github.com/eschaar/vstack/commit/0008127fafbf261fbbf6363fe9a4eb7769edfe83))

## [2.0.2](https://github.com/eschaar/vstack/compare/2.0.1...2.0.2) (2026-04-27)

### Maintenance

- **ci:** bump trufflesecurity/trufflehog from 3.94.3 to 3.95.2 ([#25](https://github.com/eschaar/vstack/issues/25)) ([5724dbe](https://github.com/eschaar/vstack/commit/5724dbe605523da2c90a4f143fa8c4a92322adf4))

## [2.0.1](https://github.com/eschaar/vstack/compare/2.0.0...2.0.1) (2026-04-27)

### Maintenance

- **ci:** bump actions/download-artifact from 7 to 8 ([#26](https://github.com/eschaar/vstack/issues/26)) ([24d5a58](https://github.com/eschaar/vstack/commit/24d5a585c37fe8097de41863e0085917e81a376f))

## 2.0.0 (2026-04-26)

CLI architecture refactor and manifest package extraction. **BREAKING CHANGE** — import paths have changed.

### BREAKING CHANGES

- `vstack.cli.commands` removed. `CommandService` and command classes now live in dedicated modules (`vstack.cli.service`, `vstack.cli.install`, `vstack.cli.verify`, etc.).
- Manifest persistence classes moved to new `vstack.manifest` package (`vstack.manifest.store`).

### Features

- `vstack manifest upgrade --backfill`: retroactively compute and write checksums for tracked manifest entries with no checksum.
- New `vstack.manifest` package with schema-versioned manifest read/write and `content_hash` utility.
- 12 focused CLI modules replacing the monolithic `commands.py`.
- mypy type checking added as a quality gate (106 files, 0 errors).
- 4 new ADRs: manifest schema versioning (014), conservative install defaults (015), atomic manifest writes (016), checksum backfill (017).

### Fixes

- `InstallCommand._version_gt` no longer raises `TypeError` when `existing` version is `None` on first install.

### Maintenance

- Full test suite restructured: per-module test files, `TestClass` layout, catch-all files deleted. Test count: 288 → 342.
- End-to-end integration tests consolidated into `tests/vstack/test_integration.py`.

## 1.3.6 (2026-04-22)

README and PyPI README badge/layout alignment.

### Fixes

- Fixed oversized logo rendering in `README-pypi.md` by constraining image width.
- Fixed duplicate title/branding in `README-pypi.md` by removing redundant `# vstack` heading.
- Fixed badge ordering so badges render beneath the logo in `README-pypi.md`.
- Fixed PyPI version badge formatting in both `README.md` and `README-pypi.md` to show the raw version (no `v` prefix).
- Fixed verify/security workflow badges in both `README.md` and `README-pypi.md` by removing `branch=main` filter so PR-based workflows report status correctly.

## 1.3.5 (2026-04-22)

Changelog and PyPI packaging metadata alignment update.

### Maintenance

- Corrected changelog version history from 1.3.0 onward so entries align with actual created tags and release chronology.
- Switched published long description source from `README.md` to `README-pypi.md` for PyPI-compatible rendering.
- Added PyPI-focused project metadata in `pyproject.toml`: `keywords`, `classifiers`, and `project.urls`.
- Added explicit repository guidance to keep `README-pypi.md` in sync with `README.md`.

### Features

- Added a dedicated `README-pypi.md` with PyPI-safe links, badges, and a concise DX-first quickstart.

## 1.3.4 (2026-04-22)

Release build versioning fix: explicit plugin activation and full history checkout.

### Fixes

- Fixed CI release builds still producing `0.0.0` artifacts by calling `poetry dynamic-versioning` explicitly before `poetry build`. Poetry reads the version once at load time — the plugin must be active and called before the build step runs.
- Fixed release build tag visibility by setting `fetch-depth: 0` on the tag-pinned checkout so `git describe` can traverse full history.
- Fixed dynamic versioning compatibility in `pyproject.toml` by switching to PEP 621 dynamic versioning (`project.dynamic = ["version"]`) and keeping the placeholder at `tool.poetry.version`.
- Fixed `poetry dynamic-versioning` compatibility by removing unsupported `tool.poetry-dynamic-versioning.fallback-version`.
- Fixed release race conditions by adding workflow `concurrency` controls, including serialized main release execution.
- Fixed release integrity by creating the GitHub release only after PyPI publish succeeds.
- Fixed tag existence validation to check `refs/tags/<version>` directly instead of a generic ref lookup.
- Fixed rerun friction after failed release attempts by automatically deleting the freshly created tag when build or publish fails.
- Added post-build wheel smoke test (`pip install --no-deps` + `vstack --help`) before artifact upload to avoid network-dependent dependency resolution.
- Clarified PR workflow concurrency comments in `security.yml` and `verify.yml` to match `github.ref` behavior (`refs/pull/<id>/merge`).

## 1.3.3 (2026-04-22)

Release build plugin activation fix.

### Fixes

- Fixed CI release builds producing `0.0.0` artifacts by installing `poetry-dynamic-versioning` as a Poetry plugin via `pipx inject` in the release build job.
- Fixed release build reproducibility by pinning the Poetry CLI version (`POETRY_VERSION`) in workflow environment configuration.
- Fixed CI drift by aligning Poetry installation to the same pinned version across `release.yml`, `qa.yml`, `verify.yml`, and `security.yml`.

## 1.3.2 (2026-04-22)

Release build version-guard fix.

### Fixes

- Fixed release build determinism by checking out `refs/tags/<version>` in the build job instead of building from a moving branch ref.
- Fixed accidental `0.0.0` package publishing by validating that HEAD is pinned to the expected release tag before build and that produced artifacts include the expected version.

## 1.3.1 (2026-04-22)

Release workflow and test isolation fixes.

### Fixes

- Fixed release workflow trigger: switched from `pull_request: closed` to `push: branches: [main]` so the workflow runs under `refs/heads/main` and satisfies the PyPI environment deployment branch protection rule.
- Fixed `build` job checkout configuration so `poetry-dynamic-versioning` can read git tags during the build.
- Fixed `download-artifact` version mismatch (`v5` → `v7`) to align with `upload-artifact@v7`.

## 1.3.0 (2026-04-22)

DX, onboarding, and PyPI publishing release.

### Features

- Added GitHub Discussion templates for onboarding and adoption feedback:
  - `onboarding-feedback`
  - `first-run-report`
  - `model-cost-feedback`
- Added team setup guidance in `README.md` with project-first install flow and expected outcomes.
- Added explicit expected output examples for first install validation in `README.md`.
- Added a troubleshooting decision flowchart in `README.md`.

### Maintenance

- Restructured `README.md` for faster onboarding with clearer quick paths, role usage guidance, and troubleshooting navigation.
- Updated architect and product agent template model ordering and regenerated installed agent artifacts.
- Updated generated artifact metadata and aligned generation tests with current template output.
- Added PyPI publish job to release workflow using OIDC trusted publishing (no API tokens required).

### Fixes

- Fixed `test_install_and_verify_exits_zero` writing generated artifacts into the repository root instead of an isolated `tmp_path`.

## 1.2.5 (2026-04-21)

CI dependency maintenance release.

### Maintenance

- GitHub Actions: bumped `actions/checkout` from v5 to v6.

## 1.2.4 (2026-04-21)

CI dependency maintenance release.

### Maintenance

- GitHub Actions: bumped `actions/upload-artifact` from v4 to v7.

## 1.2.3 (2026-04-21)

Release workflow dependency maintenance.

### Maintenance

- GitHub Actions: bumped `softprops/action-gh-release` from v2 to v3.

## 1.2.2 (2026-04-21)

Security workflow dependency maintenance.

### Maintenance

- GitHub Actions: bumped `trufflesecurity/trufflehog` from `3.88.2` to `3.94.3`.

## 1.2.1 (2026-04-21)

README rendering fix release.

### Fixes

- Fixed Mermaid flowchart syntax in `README.md` so GitHub renders the role-flow diagram correctly.

## 1.2.0 (2026-04-21)

CLI provenance verification and documentation system alignment.

### Features

- CLI artifact provenance verification against the install manifest.

### Maintenance

- Refactored CLI parser flow into a `CommandLineParser` class and simplified install and verify control flow.
- Refactored frontmatter serialization internals (instance-method serializer, naming cleanup, and reduced nested parse/validation flow).
- Aligned hand-authored Markdown docs toward Mermaid-first diagram usage, with ASCII as fallback where needed.
- Updated skill template guidance and regenerated installed skill artifacts to adopt the Mermaid-first diagram convention.
- README branding/header refreshed with centered logo and badges plus light/dark logo switching.
- Centralized commit and branch policy in `cchk.toml` and wired local `pre-commit` hooks for commit-message and pre-push branch validation.
- Removed hard CI scope allowlist enforcement; commit scopes are now guidance-level in documentation rather than a strict gate.
- Fixed multiple documentation link paths under `docs/design/` so relative Markdown links resolve correctly on GitHub.
- Updated `CONTRIBUTING.md` commit-policy wording to match the current `cchk.toml` enforcement model.
- Strengthened generated skill footer tests to assert the `AUTO-GENERATED` and `VSTACK-META` footer structure at end-of-file.

## 1.1.0 (2026-04-20)

Runtime response-style control via the new `concise` skill.

### Features

- New `concise` skill — runtime response-style toggle with three density modes:
  - `concise normal` — full, explicit explanation depth.
  - `concise compact` — shorter prose, unchanged technical accuracy (default for most roles).
  - `concise ultra` — maximum brevity; narrative filler removed, technical correctness preserved.
  - `concise status` — reports active mode, session override, agent default, and auto-clarity override state.
  - Aliases: `concise on` → `compact`, `concise off` → `normal`.
- Per-role default concise modes wired into all 6 agent templates: `product=compact`, `architect=normal`, `designer=compact`, `engineer=compact`, `tester=ultra`, `release=compact`.
- Auto-clarity override: security warnings, destructive actions, and multi-step sequences always force `normal` regardless of active mode.

### Maintenance

- All 6 role agent templates now reference `@#concise` in their `## skills you use` section.
- `EXPECTED_CANONICAL_NAMES` in `tests/conftest.py` now imports from `vstack.cli.constants` instead of duplicating the list.
- `README.md` updated with `concise` commands, per-role defaults table column, and verbosity control tips.
- `docs/design/skills.md` updated with `concise` row in the skills table.
- All six role agents (`product`, `architect`, `designer`, `engineer`, `tester`, `release`) now follow a shared structure:
  - `responsibilities and scope`
  - `principles`
  - `communication style`
  - `gate moments and handoffs`
  - `how you work`
  - `deliverables and success criteria`
  - `failure and escalation rules`
  - `skills you use`
- Added shared agent-skill boundary partial and wired it across all agents.
- Moved procedural detail out of agents into skills to keep agents outcome-focused and reduce template size.
- Release flow clarified: `release-notes` now explicitly owns both `docs/releases/{date}.md` and `CHANGELOG.md`; `pr` remains responsible for push/PR creation.
- Release and tester gating now treat performance baseline and observability evidence as required-for-scope artifacts rather than unconditional requirements.
- Added explicit `Deliverable and artifact policy` sections where needed across architecture/design/verification/release-related skills.
- Added explicit observability checks in verification flows (`inspect` and `verify`) for logs, metrics, traces, and alert/runbook evidence.
- Regenerated `.github` installed artifacts to match updated templates and policies.

## 1.0.5 (2026-04-19)

Workflow hardening and release-manifest refresh.

### Fixes

- GitHub Actions workflows now declare explicit `permissions` to satisfy policy checks and follow least-privilege defaults.

### Maintenance

- `release.yml` now defaults to read-only workflow permissions and scopes `contents: write` to the `version-and-release` job only.
- `qa.yml`, `security.yml`, and `verify.yml` now declare explicit workflow-level `permissions`.
- `verify.yml` normalized to use `on:` (unquoted) for style consistency with other workflows.
- `.github/vstack.json` refreshed via install to record the latest generated artifact manifest metadata.

## 1.0.4 (2026-04-19)

Skill expansion and documentation alignment update.

### Features

- Six new skills: `migrate`, `openapi`, `refactor`, `onboard`, `dependency`, `incident`.
  - `migrate` — database migration review: zero-downtime analysis, expand/contract, rollback plans, index safety, batched backfills.
  - `openapi` — OpenAPI 3.1 spec writing and review: resource naming, HTTP semantics, status codes, error conventions, pagination, security schemes, versioning.
  - `refactor` — structured refactoring without behavior change: smell identification, incremental plan, step-by-step execution with test verification at each step.
  - `onboard` — contributor onboarding guide generation: prerequisites, setup, test commands, env vars, architecture overview, good first issues → `CONTRIBUTING.md`.
  - `dependency` — full dependency health audit: vulnerability scanning, outdated packages, licence compliance, transitive risk, pinning policy, supply chain hygiene.
  - `incident` — incident analysis and blameless post-mortem writing: timeline reconstruction, 5-Whys root cause, contributing factors matrix, action items → `docs/postmortems/YYYY-MM-DD-*.md`.

### Fixes

- `refactor` skill: removed outer ```` ```bash ```` fences wrapping `{{RUN_TESTS}}` partial (which already includes its own fence).
- `onboard` skill: fixed nested fence issues in step 5 CONTRIBUTING.md example and step 6 README snippet.

### Maintenance

- `engineer`, `designer`, `tester`, `product` agent templates updated with skill references for all new skills.
- `docs/design/skills.md` updated with full skill table including all new skills and their primary roles.
- `README.md` role–skill table updated to reflect new primary skills per role.
- `README.md` project structure diagram updated to include `instructions/` and `prompts/` template directories and the correct `docs/` subdirectory layout.
- `.github/copilot-instructions.md` updated: system structure diagram now includes all four template artifact types (`skills`, `agents`, `instructions`, `prompts`); hand-authored `.github/` exceptions listed explicitly; install table extended with `instructions` and `prompts` rows.

## 1.0.3 (2026-04-19)

Community health and release workflow update.

### Features

- `CODEOWNERS` file.
- GitHub issue templates: `bug_report.yml`, `feature_request.yml`, `config.yml`.
- Pull request template (`.github/pull_request_template.md`).
- `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md` community health files.

### Maintenance

- Release workflow title format updated to `Release vX.Y.Z (YYYY-MM-DD)`.

## 1.0.2 (2026-04-17)

Release workflow fix.

### Fixes

- Release workflow: corrected Poetry setup order and opted in to Node 24 to resolve runner deprecation warnings.

## 1.0.1 (2026-04-17)

Tooling and release hygiene update focused on making local and CI verification match.

### Features

- Repo-local `.python-version` for consistent pyenv interpreter resolution.
- Tox-based multi-version test execution across Python 3.11, 3.12, 3.13, and 3.14.
- Pre-commit hooks expanded: `trailing-whitespace`, `end-of-file-fixer`, `check-toml`, `check-yaml`, `ruff`, `ruff-format`.

### Maintenance

- `pyproject.toml` migrated from `[tool.poetry]` to PEP 621 `[project]` form; `version = "0.0.0"` is a build-time placeholder overwritten by `poetry-dynamic-versioning`.
- Python support metadata is now explicitly bounded to 3.11–3.14.
- QA workflow now runs a Python test matrix across all supported runtimes.
- Local developer workflow now documents pyenv as the standard multi-version setup.
- Coverage gate raised back to 100%.
- `make test` now exercises every supported Python version when interpreters are installed.

### Fixes

- CI workflows: `pipx install poetry` now runs before `actions/setup-python` so the `cache: poetry` lookup always succeeds.
- CI workflows: bumped `actions/checkout@v4` -> `v5` and `actions/setup-python@v5` -> `v6` to resolve Node.js 20 deprecation warnings.

## 1.0.0 (2026-04-01)

Initial public baseline for the VS Code-native vstack system.

### Features

- Python package layout under `src/vstack/` with runtime entrypoints:
  - `vstack` CLI
  - `python -m vstack`
- Generic artifact generation system:
  - `GenericArtifactGenerator`
  - `ArtifactTypeConfig`
  - manifest tracking via `vstack.json`
- Frontmatter system:
  - parser, schema validation, and builder
  - support for `str`, `bool`, `list`, `object-list`, and `raw`
- Agent templates and generation for six fixed roles:
  - product, architect, designer, engineer, tester, release
- Canonical skill set and generation pipeline based on source templates.
- Repository docs set:
  - architecture/design/workflow/skills docs
  - ADR set under `docs/architecture/adr/`
- Test suite for artifacts, frontmatter, CLI, agents, and skills.

### Maintenance

- Migrated to VS Code Agent artifacts and install-time generation model.
- Skill metadata model moved to per-skill `config.yaml`; `template.md` is body-only.
- Skills now follow a documented minimum body contract.
- Skill frontmatter output aligned to supported fields:
  - `version` kept in source config for install/version tracking, not emitted in generated `SKILL.md`
  - `allowed-tools` not emitted due to inconsistent support
- Placeholder governance moved to explicit registry mapping.
- Legacy generator scripts and template/registry structure from earlier layout.
- Deprecated skill aliases and stale references (including freeze/unfreeze flow remnants).
- Full suite passing at release cut.
- Coverage at 100%.
