---
title: 2026-11-29 同步汉化上游 ReachForStar/zed-ZH_CN（233 提交）：同步对象纠错与 6 处冲突
type: query
tags: [upstream-merge, fork, sync, i18n]
created: 2026-11-29
updated: 2026-11-29
status: active
---

# 2026-11-29 同步汉化上游

## 范围

- 合并基点：`4595b8478b`（2026-11-13，v1.29.1 发布的 wiki 提交）。
- 上游同步对象：`ReachForStar/zed-ZH_CN` 的 `main`（`49efe3e48c`，2026-11-26），领先 233 个提交、822 个文件（+67937 / −21900）；其中含 135 个 `zed-industries/zed` 提交，代码基线到 `f126950f9d`（上游 `Cargo.toml` 为 1.31.0）。
- 合并落点：本仓库 `main`；版本号按用户指定改为 `1.31.0`（`crates/zed/Cargo.toml`、`Cargo.lock`、`README.md`、`RELEASE_NOTES.md` 四处一致）。

## 同步对象纠错（本轮最大教训）

首轮误把 `zed-industries/zed` 当成“上游”直接合并：821 个文件变更、35 处冲突，且冲突几乎全是「上游改结构 × 汉化改文案」，取上游侧就会把 `t!` 回退成英文。用户指出上游是 `ReachForStar/zed-ZH_CN` 后：

1. 把已做的英文合并存为 `wip/zed-industries-1.32` 分支（本地，未推送）后 `git reset --hard 97c439ccd0`；
2. 改合 `zhcn/main`，冲突降到 **6 处**，且没有一处需要裁决 Rust 代码。

结论：`zed-industries/zed` 是汉化上游自己的英文上游，本仓库只跟 `ReachForStar/zed-ZH_CN`；已把该判定写进 [fork 同步模式](../concepts/fork-upstream-sync.md)。

## 冲突与判定（6 处）

| 文件 | 判定 |
| --- | --- |
| `crates/zed/Cargo.toml` | 上游 1.31.0 × 本仓库 1.29.3 → 按用户指定取 1.31.0 |
| `Cargo.lock` | 同上（`zed` 条目版本行），冲突解决后交 `cargo metadata` 重裁 |
| `README.md` | 「CI / 发布」保留本仓库 Linux-only 与 `ubuntu-latest`；「版本号」「分支策略」取上游并改为 1.31.0 |
| `RELEASE_NOTES.md` | 以 v1.31.0 重写：上游更新段取汉化上游，另保留本仓库 libstdc++/焦点句柄/ACP 自动压缩三项修复；验证段区分「汉化上游侧(已构建)」与「本仓库侧(按要求未构建)」 |
| `docs/wiki/concepts/fork-release-publishing.md` | 保留本仓库仓库地址与 Linux-only 打包要点，吸收上游新增的「仓库地址两处字面量」「`verify_version` 需 token」「版本号超前时更新说明为空」三条 |
| `docs/wiki/index.md` | 合并为一条：Linux-only + 新增上游知识，记录含 v1.31.0 |

另：`CLAUDE.md`/`GEMINI.md` 在本仓库是指向 `.rules` 的软链，汉化上游已不含这两个软链（只保留 `.rules` + `AGENTS.md` 软链）→ 合并会删掉，按本仓库习惯 `git checkout HEAD -- CLAUDE.md GEMINI.md` 恢复。

## 汉化

- 合并带入并补齐 11 个键：`agent_ui.thread_view.open_plan_file` / `cycle_response_speed` / `sandbox_source_path` / `sandbox_target_path`、`agent_ui.config_options.agent_options`、`settings_ui.skills_setup` 远程主机两键、`sidebar.new_thread.create_worktree_in`、`git_ui.git_panel.saved_model_unavailable_hint` 等；`tokens_10` 英文文案随上游改为 `$10/month in GPT Luna credits`。
- `scripts/i18n/check-missing-keys.py`：代码静态引用 4003 键、en 4065、zh-CN 4065，0 问题。

## fork 特性核对

- `script/bundle-linux` 仍不打包 `libstdc++`（仍是有意为之，注释在脚本内）；`release.yml` 只有 `verify_version` / `bundle_linux_x86_64` / `release` 三个 job，全部 `ubuntu-latest`；`.github/workflows/` 仍只有 `release.yml` 与 `run_tests.yml`（`run_tests` 仍是 `check_style` + `clippy`）。
- `git_ui` 焦点句柄仍是结构体字段简写；`acp_thread` 的 `maybe_trigger_auto_compact`/`auto_compact_armed`、`fs` 的 `check_watch_health`、`tabular_data_preview` 的 `render_settings_panel` 挂载 `TableView` 均在。
- `third_party/notify` path vendor 保留（`Cargo.lock` 中 notify 无 source），`README.md` 顶部两行 `[!IMPORTANT]` 完好。

## 校验

- 按要求本轮**未构建**（用户明确「不需要构建」）。
- 已完成：冲突全消解（全仓无 `<<<<<<<`/`>>>>>>>` 残留）、`check-missing-keys` 0 问题、`Cargo.lock` 经 `cargo metadata`（cargo 1.96 + aliyun 镜像，独立 `CARGO_HOME`/`RUSTUP_HOME`）重裁并与 `crates/zed/Cargo.toml` 版本一致、workflows 仍只有两个。
- 环境注意：`rust-toolchain.toml` 已随上游升到 1.100.0，本机只有 1.96.0 且 `static.rust-lang.org` 不可达，所以构建/`cargo fmt` 无法执行；`cargo metadata` 用工具链内 `cargo`/`rustc` 直调（绕过 rustup shim）可行。

## 遗留

- 本地 `wip/zed-industries-1.32` 分支是错误基线的产物，确认不需要后删除。
- 合并提交尚未推送；发布需按 [fork 发布流程](../concepts/fork-release-publishing.md) 打 `v1.31.0` 标签。
- 汉化上游的 `pdf-render` AGPL 许可证门禁知识只适用于其三平台流水线，本仓库 Linux-only 流程未跑 `cargo about`，故未写入本仓库发布文档。

## 关联页面

- [汉化 fork 同步 upstream 的合并模式与特性保留清单](../concepts/fork-upstream-sync.md) — 同步对象、fetch 方式与冲突解法。
- [fork 发布 release 的流程与版本号策略](../concepts/fork-release-publishing.md) — 版本号与打包链路。
- [2026-11-26 合并 upstream/main（1.32 开发线，11 提交）](upstream-merge-2026-11-26.md) — 汉化上游侧的上一轮合并记录。
