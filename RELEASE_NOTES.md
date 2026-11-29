本版本发布为 **v1.31.0**，版本号与上游 `main` 的 `crates/zed/Cargo.toml` 一致（上游正式发布线最新为 v1.29.3）。代码基线为 upstream/main 的 `f126950f9d`（上游 `Cargo.toml` 为 1.31.0）。本次从汉化上游 `ReachForStar/zed-ZH_CN`（`49efe3e48c`）合并 233 个提交，其中含 135 个上游提交；另含本仓库 Linux 打包与发布链路修复（见下）。

### Zed 上游更新（1.30.0 之后）

- **智能体**：ACP SDK 由 5.2.0 升到 5.4.0，跟进 schema 1.18 的规则变更与 v2 会话行为；ACP 配置项整体整理进智能体输入框（overflow 菜单 + 分类快捷键提示）；智能体面板显示外部智能体的授权状态；全局技能支持 SSH / WSL / dev container；新增 Ultrafast 响应速度选择器（`fast_forward_ultrafast` 图标）；`read_file` 接受字符串形式的行号；`always_confirm` 规则会在项目内文件编辑时弹确认；线程保存改为 zstd 流式写入；结构化保留模型拒答详情与未显示文本的 Anthropic thinking；保留 OpenAI Responses 的 prompt caching。
- **沙箱（新 Linux 沙箱）**：`sandbox_linux` 重写，代理事件、TCP 端口与 Unix socket 授权、隐藏路径，`mkdir` 放宽容忍度并去掉超时。
- **git**：提交视图尽快折叠缓冲区、新增提交信息模型选择器、合并 URL 在命令与输出 toast 中统一、一次 git 进程批量加载多个缓冲区的 diff base、失败后重试 diff、修复 blame 大未跟踪文件的 broken pipe。
- **gpui**：macOS 原生视图合成进场景并修焦点/按键等价/鼠标问题、SVG 变换动画不再重渲染视图、keystroke 先匹配再判上下文、Windows 剪贴板行尾规范化、新增 `simulate_window_scale_factor_change` 测试 API。
- **性能**：文件系统 watcher 路径匹配与 `WatchKey` 哈希快路径、worktree 扫描与更新、proto/worktree 更新、语言缓冲区操作线性化，编辑器 shaping 与补全排序减少克隆；大量 crate 的死代码与多余检查清理。
- **界面与编辑**：工作区菜单按 Delta checkout 分组显示、空目录不再显示展开箭头、`./` `../` 相对搜索、TypeScript/TSX 类型高亮修复、Vim `*`/`#` 与 `:s` 行为对齐、`which_key` 弹层置顶、onboarding 滚动时头部固定、toggle button 仅图标变体、通知服务调用移出 UI 线程。
- **其他**：官方 Snap 包、共享仓库走 HTTPS 拉取、Go/Rust 等扩展与安装器条款更新、corgi/Nix 构建支持、ACP registry 智能体在 musl Linux 上优先 musl 构建。

完整上游对比：https://github.com/zed-industries/zed/compare/27bbbc1cc4...f126950f9d

### 修复 (本 fork)

- **删除/回收站确认框**：恢复上游统一的 `ProjectPanel::build_removal_prompt`，未保存改动警告重新并入提示正文（此前 fork 的内联旧实现把它放进了副标题，导致行为与上游测试描述不一致）。
- **项目面板重命名**：恢复上游的 `window.is_window_active()` 守卫，切换键盘布局或切到其他应用后重命名/新建输入不再被取消。
- **ACP 工具位置**：跟随上游 `location()` 新语义（未解析位置也返回原始位置、解析结果在第二项），目录跳过逻辑与回归测试同步调整。
- **ACP 面板统计与自动压缩**：智能体在回合响应里上报的 input/output 用量不再被 `acp-beta` 门禁丢弃，ACP 面板能显示每轮 token 统计；自动压缩改为按智能体上报的前台活动判定空闲、排除 Zed 无权发 prompt 的子会话，并在回合结束上报 Idle 时补一次阈值检查；达到阈值但缺少 `compact` 命令、已触发未重新武装、用量回落重新武装三种情况各有日志。
- **git 面板历史标签焦点边框**：构造函数把结构体字段写成了新建的焦点句柄，订阅与实际字段不是同一个，键盘焦点边框从不显示；改回共用同一句柄。
- **Linux 包在非 GCC 12 环境无法启动**：旧包把构建机的 `libstdc++.so.6` 一并打进安装包，经 `RPATH` 覆盖系统库，宿主 Mesa 的 Vulkan 驱动加载失败（`No GPU adapters found`）。现在 `script/bundle-linux` 不再打包 `libstdc++`，构建机改用 `ubuntu-latest`，`.deb` 自动声明 `libstdc++6` 依赖。

### 保留的 fork 特性

- 上下文压缩后的条目回收（`drop_compacted_entries`）、外部智能体的自动压缩触发与三档日志。
- `fs_watcher` 健康检查（`check_watch_health` + `WatchBackend::watched_paths`，watch 丢失自动重扫）。
- 表格与 SQLite/CSV 预览的内联设置面板（挂载在上游 `TableView`）。
- Markdown 标题内 KaTeX 字号与 `pending_heading_scroll` 滚动。
- `third_party/notify` path vendor（含 Windows 溢出修复）、`README.md` 顶部两行提示。

### 汉化 (本 fork)

- 合并带入并补齐 11 个键（如 `agent_ui.thread_view.open_plan_file` / `cycle_response_speed` / `sandbox_source_path` / `sandbox_target_path`、`agent_ui.config_options.agent_options`、`settings_ui.skills_setup` 的远程主机两键、`sidebar.new_thread.create_worktree_in`、`git_ui.git_panel.saved_model_unavailable_hint`）。
- en / zh-CN 双侧键集合一致（各 4065 键），`scripts/i18n/check-missing-keys.py` 0 问题。

### 安装包与发布链路

- **Ubuntu / Debian**：`zed-zh-cn_1.31.0_amd64.deb`，安装到 `/usr/lib/zed`，注册 `/usr/bin/zed`、桌面项与图标；`Depends` 由 `ldd` 实测推导，并对 Ubuntu 24.04 的 t64 改名写备选。另附 `zed-linux-x86_64.tar.gz`。
- **构建机**：`ubuntu-latest`（GCC ≥ 13，`GLIBCXX` ≥ 3.4.33）；本轮只发布 Linux 产物（`.deb` 与 `tar.gz`），不产出 Windows / macOS 安装包。
- **版本号**：`1.31.0` 与上游 `main` 一致，高于上游最新正式 release 1.29.3；`release.yml` 校验其不低于上游正式版、与 `Cargo.lock` 一致，且标签名与 `crates/zed/Cargo.toml` 一致。
- `run_tests.yml` 仅手动触发（`workflow_dispatch`），`check_style` 含汉化键完整性检查。

### 验证

- 汉化上游侧（合并前）：`cargo check -p zed`、`cargo check --workspace --all-targets`、受影响 crate 全量 `clippy --all-targets -- -D warnings`、`cargo fmt --all --check` 通过；acp_thread 317、agent_servers 203、agent_skills 95、agent_ui 594、git_ui 214、project_panel 150、settings_ui 72、tabular_data_preview 23、language_model_selector 8、fs 63 等测试全部通过。
- 本仓库侧（本次合并）：按要求未构建；已完成冲突全消解、`check-missing-keys` 0 问题、`Cargo.lock` 经 `cargo metadata` 重整、`.github/workflows` 仅保留 `release.yml` 与 `run_tests.yml`。

### 已知说明

- 仅提供 Linux 产物，且为未签名构建。构建机改用较新的 `ubuntu-latest` 后，二进制要求的最低 glibc 也随之抬升（当前为 Ubuntu 24.04 级别）；更旧的发行版请自行在旧环境从源码构建。
- 详细变更列表见下方自动生成的变更记录。
