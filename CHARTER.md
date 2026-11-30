# Project-Shinkirou 宪章 / Project-Shinkirou Charter

## 分支与上游贡献

- 组织自有仓库以 `main` 为唯一长期主线。独立核心由各自仓库维护、构建和发布，Manager 不代建核心。
- 引擎 fork 保留两条长期分支：默认分支 `shinki` 维护 ShinkiEMU 适配、独立核心 CI 与打包；`master` 跟踪上游，只保留上游代码及可直接提交上游的修复，不包含 ShinkiEMU 适配、组织专用打包或发布配置。
- 向上游提修复 PR 时，从 fork 的 `master` 直接提交，或从它临时建分支。上游修复可同步到 `shinki`，不得把 `shinki` 合回 `master`。其他分支只用于短期开发和评审。
- PR 和分支推送可以运行独立 CI 验证，但不会自动公开发布。遗留发布流程只在推送版本标签时构建发布，不再从分支生成滚动预发布；正式发布仍须核对对应源码、许可和实际产物。

## 发行标签

- Manager 和自研核心直接使用产品 SemVer，例如 `0.1.0-beta.11`。不加 `manager-`、`core-`、仓库名或 `v`。
- 外部核心使用 `<上游版本>-shinki-<维护序号>`，例如 `0.4.0-fix.1-shinki-9`。上游版本沿用已核对的版本标识（去掉开头的 `v`）；序号用已审查的 `release_sequence`。上游 tag 不改动，核心包和目录仍保留完整的来源标识。
- 维护者在打标签前核对命名。CI 仅用标签触发和区分发布任务，不另设格式检查；构建仍核对确切源码提交和产物。

## Branches and upstream contributions

- Organization-owned repositories use `main` as their only long-lived branch. Each standalone core is maintained, built, and released by its own repository, not by Manager.
- Engine forks keep two long-lived branches: the default `shinki` branch holds the ShinkiEMU adapter, independent core CI, and packaging; `master` tracks upstream and contains only upstream code or fixes suitable for upstream, without ShinkiEMU adapters or organization-specific packaging and release configuration.
- Submit upstream fixes directly from the fork's `master`, or from a temporary branch based on it. Bring upstream fixes into `shinki` as needed; never merge `shinki` back into `master`. Other branches are temporary development and review branches.
- Branch pushes and pull requests may run independent verification CI but do not publish releases. Legacy release pipelines build and publish only on version-tag pushes, never as rolling branch prereleases. Publication still requires review of the actual artifacts, licenses, and corresponding source.

## Release tags

- Manager and first-party cores use the product SemVer directly, for example `0.1.0-beta.11`, without `manager-`, `core-`, a repository name, or `v`.
- External cores use `<upstream-version>-shinki-<maintenance-sequence>`, for example `0.4.0-fix.1-shinki-9`. Use the reviewed upstream version without a leading `v` and the reviewed `release_sequence`. Do not move upstream tags. Keep full source provenance in the package and catalog.
- Maintainers review names before pushing a tag. CI routes tag events but does not separately enforce the naming convention. It still verifies the tagged commit and actual artifacts.
