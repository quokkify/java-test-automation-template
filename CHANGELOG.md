# Changelog

## [2.0.3](https://github.com/quokkify/java-test-automation-template/compare/v2.0.2...v2.0.3) (2026-12-14)


### 🐛 Bug Fixes

* **deps:** update q4j to v0.17.0 ([#80](https://github.com/quokkify/java-test-automation-template/issues/80)) ([ab1c6e9](https://github.com/quokkify/java-test-automation-template/commit/ab1c6e9ab2eb20d09a09ab8a378787bb60e1f6fb))


### 📦 Dependencies

* **deps:** update checkstyle to v14.5.0 ([#78](https://github.com/quokkify/java-test-automation-template/issues/78)) ([0a04b92](https://github.com/quokkify/java-test-automation-template/commit/0a04b9233911d2715fec561cc67fa370d237c4bc))
* **deps:** update com.github.spotbugs to v6.5.15 ([#77](https://github.com/quokkify/java-test-automation-template/issues/77)) ([097f9df](https://github.com/quokkify/java-test-automation-template/commit/097f9dfff80a08b5e0358efa5013431fe479ba53))
* **deps:** update gradle to v9.9.4 [security] ([#83](https://github.com/quokkify/java-test-automation-template/issues/83)) ([ef44eb1](https://github.com/quokkify/java-test-automation-template/commit/ef44eb1a712fa4036b53917ab7d3441b7f993790))


### 🧹 Chores

* **template:** update shared project template ([#81](https://github.com/quokkify/java-test-automation-template/issues/81)) ([3ef0da8](https://github.com/quokkify/java-test-automation-template/commit/3ef0da86f4da55fd5fbfffffa81ae9ec561b8ca1))
* **template:** update shared project template ([#84](https://github.com/quokkify/java-test-automation-template/issues/84)) ([29ce128](https://github.com/quokkify/java-test-automation-template/commit/29ce128e836fadd1d940abd6d5c1374cca263ba9))
* **template:** update shared project template ([#85](https://github.com/quokkify/java-test-automation-template/issues/85)) ([7ee8e10](https://github.com/quokkify/java-test-automation-template/commit/7ee8e107330b2e4bccb1af200edfa12d45a32c13))
* **template:** update shared project template ([#86](https://github.com/quokkify/java-test-automation-template/issues/86)) ([260024a](https://github.com/quokkify/java-test-automation-template/commit/260024ac479de5555a5c39417101bd811ab910c0))

## [2.0.2](https://github.com/quokkify/java-test-automation-template/compare/v2.0.1...v2.0.2) (2026-12-07)

<!-- project-toolkit:release-notes v2 -->
**At a glance:** 1 updated · 6 internal

### ⬆️ Updated

- q4j 0.15.0 → 0.16.0 ([#71](https://github.com/quokkify/java-test-automation-template/pull/71))

<details><summary>Internal changes (6 PRs)</summary>

**Dependencies**

- actions/setup-java v6.2.0 → v6.3.0 ([#70](https://github.com/quokkify/java-test-automation-template/pull/70))
- archgate 0.2.1 → 0.4.0 ([#76](https://github.com/quokkify/java-test-automation-template/pull/76))
- gradle 9.9.0 → 9.9.3 ([#68](https://github.com/quokkify/java-test-automation-template/pull/68), [#75](https://github.com/quokkify/java-test-automation-template/pull/75))

**Maintenance**

- **renovate:** adopt the supply-chain hardening and stack grouping presets ([#73](https://github.com/quokkify/java-test-automation-template/pull/73))
- **template:** update shared project template ([#74](https://github.com/quokkify/java-test-automation-template/pull/74))

</details>

## [2.0.1](https://github.com/quokkify/java-test-automation-template/compare/v2.0.0...v2.0.1) (2026-11-11)

<!-- project-toolkit:release-notes v2 -->
**At a glance:** 1 fixed · 2 updated · 6 internal

### 🐛 Fixed

- **deps:** update q4j to 0.15.0 and drop the testng workaround ([#65](https://github.com/quokkify/java-test-automation-template/issues/65)) ([0bfbc90](https://github.com/quokkify/java-test-automation-template/commit/0bfbc90bd5529f0b45e4ba53a0722f07bf6c1ba0)), closes [#64](https://github.com/quokkify/java-test-automation-template/issues/64)

### ⬆️ Updated

- dev.quokkify:config 0.14.1 → 0.15.0 ([#66](https://github.com/quokkify/java-test-automation-template/pull/66))
- q4j 0.12.2 → 0.14.1 ([#59](https://github.com/quokkify/java-test-automation-template/pull/59))

<details><summary>Internal changes (6 PRs)</summary>

**Dependencies**

- actions/setup-java v6.1.0 → v6.2.0 ([#62](https://github.com/quokkify/java-test-automation-template/pull/62))
- archgate 0.1.2 → 0.2.1 ([#63](https://github.com/quokkify/java-test-automation-template/pull/63))
- gradle 9.8.2 → 9.9.0 ([#56](https://github.com/quokkify/java-test-automation-template/pull/56))

**Maintenance**

- **template:** update shared project template ([#58](https://github.com/quokkify/java-test-automation-template/pull/58), [#61](https://github.com/quokkify/java-test-automation-template/pull/61))
- **deps:** update q4j to 0.15.0 and drop the testng workaround — Generated projects use q4j 0.15.0. Steps modules such as `dev.quokkify:rest-assured` now bring `dev.quokkify:testng` with them, and `AGENTS.md` no longer asks you to declare it next to them. Run `copier update` to refresh `AGENTS.md`. ([#65](https://github.com/quokkify/java-test-automation-template/pull/65))

</details>

## [2.0.0](https://github.com/quokkify/java-test-automation-template/compare/v1.4.0...v2.0.0) (2026-11-07)

<!-- project-toolkit:release-notes v2 -->
**At a glance:** ⚠️ 1 breaking · 1 fixed · 5 updated · 31 internal

### ⚠️ Breaking changes

> [!WARNING]
> replace the q4j architecture gate with the ArchGate plugin ([#53](https://github.com/quokkify/java-test-automation-template/pull/53))
>
> Breaking change. Projects generated before 2.0.0:
>
> **After the update, the project has no architecture gate.** The migration removes the q4j gate but does not apply the ArchGate plugin. The gate stays disabled until section 3 of `docs/agents/architecture-verification.md` is done.
>
> 1. `copier update --trust --vcs-ref v2.0.0` (or later). The migration removes the old gate, and the build works again without it. Fix every `WARNING` line it prints.
> 2. Follow section 3 of `docs/agents/architecture-verification.md`: add the `archgate` version, library and plugin to the catalog; apply `alias(libs.plugins.archgate)` and the `archgate { }` block in `build.gradle`; add the two `testImplementation` lines; check that the services file exists.
> 3. Replace `verifyArchitecture` with `archgateCheck` in CI task lists.

### 🐛 Fixed

- **release:** show dependency updates in release notes ([#32](https://github.com/quokkify/java-test-automation-template/pull/32))

### ⬆️ Updated

- q4j 0.9.0 → 0.12.2 ([#18](https://github.com/quokkify/java-test-automation-template/pull/18), [#21](https://github.com/quokkify/java-test-automation-template/pull/21), [#23](https://github.com/quokkify/java-test-automation-template/pull/23), [#24](https://github.com/quokkify/java-test-automation-template/pull/24), [#26](https://github.com/quokkify/java-test-automation-template/pull/26))

<details><summary>Internal changes (31 PRs)</summary>

**Dependencies**

- actions/setup-java v6.0.1 → v6.1.0 ([#28](https://github.com/quokkify/java-test-automation-template/pull/28))
- actions/setup-python v7.0.0 → v7.1.0 ([#48](https://github.com/quokkify/java-test-automation-template/pull/48))
- checkstyle 14.3.0 → 14.4.0 ([#51](https://github.com/quokkify/java-test-automation-template/pull/51))
- com.github.spotbugs 6.5.12 → 6.5.13 ([#27](https://github.com/quokkify/java-test-automation-template/pull/27))
- gradle 9.8.0 → 9.8.2 ([#22](https://github.com/quokkify/java-test-automation-template/pull/22), [#41](https://github.com/quokkify/java-test-automation-template/pull/41))
- org.aspectj:aspectjweaver 1.9.25.1 → 1.9.27 ([#47](https://github.com/quokkify/java-test-automation-template/pull/47), [#55](https://github.com/quokkify/java-test-automation-template/pull/55))
- python 3.14 → 3.15 ([#29](https://github.com/quokkify/java-test-automation-template/pull/29))

**Maintenance**

- **ci-kit:** hand off base, security, release, allure, renovate to modules ([#43](https://github.com/quokkify/java-test-automation-template/pull/43))
- **ci-kit:** hand off validate to core module ([#31](https://github.com/quokkify/java-test-automation-template/pull/31))
- **renovate:** update q4j immediately ([#17](https://github.com/quokkify/java-test-automation-template/pull/17))
- **template:** update shared project template (19 PRs, [#15](https://github.com/quokkify/java-test-automation-template/pull/15)–[#57](https://github.com/quokkify/java-test-automation-template/pull/57))

</details>

## [1.4.0](https://github.com/quokkify/java-test-automation-template/compare/v1.3.0...v1.4.0) (2026-10-06)

<!-- project-toolkit:rich-block:start -->
<!-- project-toolkit:rich-release-notes pr=13 -->
### ✨ Highlights
Projects generated from the template publish every test to Allure with its q4j steps. The agent spec says how CI must upload the results.

### 🔄 Migration
`copier update` adds `gradle/allure.gradle` and the spec. To finish adoption, follow section 3 of `docs/agents/test-reporting.md`:
- add the `aspectj` catalog entries;
- apply `gradle/allure.gradle`;
- ignore `allure-results/`;
- upload `build/allure-results` from CI.
<!-- project-toolkit:rich-block:end -->

### Features

* publish every test to Allure with its steps ([#13](https://github.com/quokkify/java-test-automation-template/issues/13)) ([1da2229](https://github.com/quokkify/java-test-automation-template/commit/1da2229967e403bbfbffc449b2e2038104ecf896))

## [1.3.0](https://github.com/quokkify/java-test-automation-template/compare/v1.2.0...v1.3.0) (2026-10-06)

<!-- project-toolkit:rich-block:start -->
<!-- project-toolkit:rich-release-notes pr=11 -->
### ✨ Highlights
Generated projects run their tests in parallel through the q4j TestNG extensions, with retries. Agents get a spec for test execution and must use `HttpStatus` constants for status codes.

### 🔄 Migration
`copier update` adds `org.testng.ITestNGListener` and the spec when they are missing. To finish adoption, follow section 3 of `docs/agents/test-execution.md`:
- add `q4j-testng`;
- replace TestNG groups with package `include`/`exclude` or `@TestGroup`;
- replace status literals with `HttpStatus` constants.
<!-- project-toolkit:rich-block:end -->

### Features

* run tests through q4j TestNG extensions and name HTTP statuses ([#11](https://github.com/quokkify/java-test-automation-template/issues/11)) ([52493f9](https://github.com/quokkify/java-test-automation-template/commit/52493f952c9750999173deec6b9718bff187e36d))

## [1.2.0](https://github.com/quokkify/java-test-automation-template/compare/v1.1.0...v1.2.0) (2026-10-05)

<!-- project-toolkit:rich-block:start -->
<!-- project-toolkit:rich-release-notes pr=8 -->
### ✨ Highlights
Projects generated from the template verify their architecture on every `./gradlew check`. `AGENTS.md` points coding agents to a spec that tells them how to adopt the gate in older projects and how to fix each finding.

### 🔄 Migration
Existing projects get the spec, `gradle/architecture.gradle`, `tools/architecture/` and, if missing, `gradle.properties` with `copier update`. To finish adoption, an agent or a person follows section 3 of `docs/agents/architecture-verification.md`: raise q4j to 0.9.0, add the catalog entries, and apply the script from `build.gradle`.
<!-- project-toolkit:rich-block:end -->

### Features

* enable q4j architecture verification ([#8](https://github.com/quokkify/java-test-automation-template/issues/8)) ([1d53c1a](https://github.com/quokkify/java-test-automation-template/commit/1d53c1a86ac9c48ba872c7b69f98c29fbf3ad0d4))


### Bug Fixes

* order starter test imports for every base package ([#9](https://github.com/quokkify/java-test-automation-template/issues/9)) ([abca592](https://github.com/quokkify/java-test-automation-template/commit/abca59219b41181f97f5947abb454c6e7203c0fd))

## [1.1.0](https://github.com/quokkify/java-test-automation-template/compare/v1.0.0...v1.1.0) (2026-10-05)

<!-- project-toolkit:rich-block:start -->
<!-- project-toolkit:rich-release-notes pr=6 -->
### 💡 Usage Examples
```sh
copier copy --vcs-ref <tag> gh:quokkify/java-test-automation-template test-automation \
  -d package_root=dev.quokkify -d package_name=marketdesk
# → src/main/java/dev/quokkify/marketdesk/{config,model,service,helper,verification,step}
#   src/test/java/dev/quokkify/marketdesk/test
```

### 🔄 Migration
Run `copier update`. When it asks for `package_root`/`package_name`, answer with your existing base package. Delete the starter files you do not need, and move your classes into the generated packages. The template README covers this. Unmodified files of the old `example` starter and `CLAUDE.md` are removed by the update.
<!-- project-toolkit:rich-block:end -->

### Features

* agent authoring guide and generated package skeleton ([#6](https://github.com/quokkify/java-test-automation-template/issues/6)) ([03cfbd9](https://github.com/quokkify/java-test-automation-template/commit/03cfbd968fa07f3e3ab76fd1434f0b6598354ef7))

## 1.0.0 (2026-10-04)


### Features

* add Java test automation Copier template ([#1](https://github.com/quokkify/java-test-automation-template/issues/1)) ([2d873b5](https://github.com/quokkify/java-test-automation-template/commit/2d873b59e838e94aee6e6268211a2749cc04a7ab))
