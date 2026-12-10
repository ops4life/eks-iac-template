# Changelog

All notable changes to this project will be documented in this file.

## [1.2.4](https://github.com/ops4life/eks-iac-template/compare/v1.2.3...v1.2.4) (2026-12-10)


### Bug Fixes

* **ci:** grant statuses:write permission for lint-pr workflow ([#56](https://github.com/ops4life/eks-iac-template/issues/56)) ([972cf1d](https://github.com/ops4life/eks-iac-template/commit/972cf1db430f47951aaab14d4a44589b5a1bd844))

## [1.2.3](https://github.com/ops4life/eks-iac-template/compare/v1.2.2...v1.2.3) (2026-12-10)


### Bug Fixes

* **ci:** migrate pull_request_target workflows to pull_request ([#55](https://github.com/ops4life/eks-iac-template/issues/55)) ([20e58ff](https://github.com/ops4life/eks-iac-template/commit/20e58ff9e12988748ab08df8664943c6dc55685e))

## [1.2.2](https://github.com/ops4life/eks-iac-template/compare/v1.2.1...v1.2.2) (2026-11-23)


### Bug Fixes

* **ci:** merge with --admin in automerge so the otto App bypass applies ([#51](https://github.com/ops4life/eks-iac-template/issues/51)) ([bcbd19a](https://github.com/ops4life/eks-iac-template/commit/bcbd19aaa57a61a5b25676a1185c7f7cc14cec04))

## [1.2.1](https://github.com/ops4life/eks-iac-template/compare/v1.2.0...v1.2.1) (2026-11-13)


### Bug Fixes

* **deps:** upgrade aws provider 6 with eks 21, vpc 6 and iam 6 modules ([#48](https://github.com/ops4life/eks-iac-template/issues/48)) ([340ad1f](https://github.com/ops4life/eks-iac-template/commit/340ad1f691b0c80c9138f62b8b9c3ee3ffaa3db4))

# [1.2.0](https://github.com/ops4life/eks-iac-template/compare/v1.1.8...v1.2.0) (2026-11-09)


### Features

* **ci:** merge minor/patch Dependabot PRs as ops4life-otto after required checks pass ([#42](https://github.com/ops4life/eks-iac-template/issues/42)) ([c8c100d](https://github.com/ops4life/eks-iac-template/commit/c8c100dcdb852cd5a8a4159b49ab548a4da4b440))

## [1.1.8](https://github.com/ops4life/eks-iac-template/compare/v1.1.7...v1.1.8) (2026-11-09)


### Bug Fixes

* **ci:** auto-merge Dependabot PRs only for minor and patch updates ([#41](https://github.com/ops4life/eks-iac-template/issues/41)) ([28a81ab](https://github.com/ops4life/eks-iac-template/commit/28a81ab14a8e7f28d76bbb5a7e95156853c20984))

## [1.1.7](https://github.com/ops4life/eks-iac-template/compare/v1.1.6...v1.1.7) (2026-11-09)


### Bug Fixes

* **ci:** pass GITHUB_TOKEN to pre-commit so tflint --init can download plugins ([#40](https://github.com/ops4life/eks-iac-template/issues/40)) ([8485137](https://github.com/ops4life/eks-iac-template/commit/8485137f4688ce13db2b3e65cb845f3aaa2b7879))

## [1.1.6](https://github.com/ops4life/eks-iac-template/compare/v1.1.5...v1.1.6) (2026-11-09)


### Bug Fixes

* retry the GitLeaks install downloads ([#39](https://github.com/ops4life/eks-iac-template/issues/39)) ([76a27cd](https://github.com/ops4life/eks-iac-template/commit/76a27cd84e2b15e3e01f87f1f3d3e46c1aa343c2))

## [1.1.5](https://github.com/ops4life/eks-iac-template/compare/v1.1.4...v1.1.5) (2026-11-09)


### Bug Fixes

* authenticate and fail fast in the GitLeaks install step ([#38](https://github.com/ops4life/eks-iac-template/issues/38)) ([f12e22e](https://github.com/ops4life/eks-iac-template/commit/f12e22e2a167f36cb363a374173cd8734d8fc206))

## [1.1.4](https://github.com/ops4life/eks-iac-template/compare/v1.1.3...v1.1.4) (2026-11-09)


### Bug Fixes

* use python 3.12 in pre-commit-ci and docs-deploy ([#37](https://github.com/ops4life/eks-iac-template/issues/37)) ([ddc6911](https://github.com/ops4life/eks-iac-template/commit/ddc6911c95503462bb4f7a719639cfbcf1015bc5))

## [1.1.3](https://github.com/ops4life/eks-iac-template/compare/v1.1.2...v1.1.3) (2026-11-09)


### Bug Fixes

* install mkdocs deps and pin terraform in pre-commit-ci ([#36](https://github.com/ops4life/eks-iac-template/issues/36)) ([b468794](https://github.com/ops4life/eks-iac-template/commit/b4687947b1fc8a8e6fa6fab581603617ab662b83))

## [1.1.2](https://github.com/ops4life/eks-iac-template/compare/v1.1.1...v1.1.2) (2026-11-09)


### Bug Fixes

* run pre-commit-ci on the PR head ([#35](https://github.com/ops4life/eks-iac-template/issues/35)) ([78e3d3e](https://github.com/ops4life/eks-iac-template/commit/78e3d3ebbb2f69328b7dd1860d05fcea2dc06462))

## [1.1.1](https://github.com/ops4life/eks-iac-template/compare/v1.1.0...v1.1.1) (2026-10-26)


### Bug Fixes

* **checkov:** skip CKV_AWS_394 on aws_availability_zones data source ([#27](https://github.com/ops4life/eks-iac-template/issues/27)) ([90c6669](https://github.com/ops4life/eks-iac-template/commit/90c66696adf92e70f07b9ded001c85fb7e688105))
* **ci:** fall back to github.token in pre-commit workflow ([#28](https://github.com/ops4life/eks-iac-template/issues/28)) ([1723dff](https://github.com/ops4life/eks-iac-template/commit/1723dff7b354be33104ae8d4e92b52b677090a6e))
* **ci:** install checkov with pipx to avoid breaking pre-commit's virtualenv ([#29](https://github.com/ops4life/eks-iac-template/issues/29)) ([ae43244](https://github.com/ops4life/eks-iac-template/commit/ae43244490bc85c02b7af4e28c165016b28be2dc))

# [1.1.0](https://github.com/ops4life/eks-iac-template/compare/v1.0.0...v1.1.0) (2026-02-19)


### Features

* **docs:** add MkDocs documentation system with GitHub Pages deployment ([dc70f35](https://github.com/ops4life/eks-iac-template/commit/dc70f35bd469b670453afd9cd446cf2662c9fe27))

# 1.0.0 (2026-02-19)


### Features

* initial EKS infrastructure template ([b50636f](https://github.com/ops4life/eks-iac-template/commit/b50636f5afd51761799792c0a048a68e463696ea))
