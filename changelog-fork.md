# Changelog · Personal Fork

本文件只记录本个人 fork 相对上游 [tungloong/dsh-t3-inbox](https://github.com/tungloong/dsh-t3-inbox) 的改动；上游发布历史见上游仓库的 tags / releases。

- 上游基线：`v0.2.7`（`0fcaf5d`）
- 本 fork 分支：`fork-main`（原 `feat/footer-view-switch`、`fork/main`）
- 当前版本：`0.2.7-fork.3`

## 0.2.7-fork.3 — 2026-12-30

### Added

- **DSH 版本敏感点笔记**（`notes/版本敏感点.md`）：新建 16 行契约表，覆盖宿主注入服务、宿主事件、`typert` 严格远程协议、客户端服务与 slots、侧栏 DOM / CSS 接缝、兼容性门禁；附「顺带记住的三条」（上游更新频率低、兼容主要靠本 fork 自己跟）与核对记录。
- **Fork 专属说明**（`README-fork.md`）：汇总本地 `link:` 安装、fork 改动摘要、分支与远端策略、DSH 版本维护与验证命令；上游 `README.md` / `README.zh.md` 顶部的 fork 提示精简为一行链接，减少后续 rebase 上游时的文档冲突。

### Compatibility

- **核对 DeepSeek Harness 0.4.0-rc.2**（源码层 + 运行版实机）：兼容，无需改代码或声明；`engines.dsh` 与 `@deepseek-ai/dsh-typert-protocol` peer 范围保持 `>=0.2.2-rc.1 <0.5.0-0`。
- **验证环境**：DSH 0.4.0-rc.2 运行版实机；`node --check` 7 个 JS 文件通过，自带测试 180/180 通过。

## 0.2.7-fork.2 — 2026-12-28

### Added

- **底栏视图切换胶囊**：在原生工作区侧栏底部和收件箱侧栏底部都提供在「收件箱 / 工作区」之间切换的按钮（`sidebar.footer.action` 与 `.t3i-foot`）。
- **原生工作区视图的底部账号行布局**：宽侧栏下通过 CSS Grid 让「收件箱」按钮与账号/设置触发行共享最底行（`settingsArea` 在左列，视图切换在右列，列间距 8px）；「新版本」与「收件箱」各自占位、不重叠；“全局面板”行保持整行在上方。56px 折叠轨道保持原有的上下堆叠图标布局。
- **中性灰切换按钮样式**：`工作区` 与 `收件箱` 两个切换按钮共用 `.t3i-view-switch-pill`，尺寸与宿主“新版本”按钮一致（28px 高、`--dsw-radius-sm` 圆角、12px/500 字体、14px 图标 + 4px 间距），配色采用中立灰：`label-primary 14%` 边框、`4%` 浅底、`8%` hover 底色与次级文字色，自动适配浅色 / 深色主题。
- **收件箱底栏节奏对齐**：`.t3i-foot` 最小高度 52px，与宿主底部账号行对齐；左下角仍只有齿轮设置按钮，不引入账号头像或“新版本”按钮。

### Changed

- **项目缩写徽标字体**：会话列表左侧 16px 项目字母徽标（`.t3i-mono`，如 “SR”）不再使用等宽字体栈（Windows 下回退到 Courier New，呈衬线外观），改为 `var(--dsw-font-family, ...)`（Windows 下为 Segoe UI），保留 700 粗体并跟随 DSH 用户字体设置；同时移除 SVG `<text>` 的 `textLength` / `lengthAdjust="spacingAndGlyphs"`，避免比例字体下窄字母被横向拉伸。

### Fixed

- **视图切换在 DSH 客户端 Cordis 代理下报错**（`e7737a0`）：
  - 修复点击“收件箱”无反应的两个问题：`getUiSessionStatus` 通过 `ctx.get(...)` 读取可选服务时可能触发 Cordis 4.2.x 客户端代理的 `RangeError: Maximum call stack size exceeded`，以及在事件回调中访问未声明的 `uiSession.sessionStatus` 关联属性时抛出 `cannot get property "uiSession.sessionStatus" without inject`。
  - 改为通过声明式 `ctx.inject(['uiSession', 'uiSession.sessionStatus'], ...)` 捕获 `sessionStatus` 与 `pendingInteractions`；`ctx.get` 仅作为带失败熔断的兜底保留，读取代理属性时增加异常保护。
  - 新增回归测试：即使 `ctx.get` 抛 `RangeError`，`setMode('native' / 'inbox')` 仍能正常切换并读取会话状态。

### Compatibility

- **适配 DeepSeek Harness 0.4.0-rc.1**（`7eb4112`）：
  - `sessions.searchStream` 分页帧（`matches` / `done`）适配，并在旧版没有 `searchStream` 时回退到 `sessions.search`。
  - `engines.dsh` 与 `@deepseek-ai/dsh-typert-protocol` peer 范围放宽为 `>=0.2.2-rc.1 <0.5.0-0`。
- **验证环境**：DSH 0.3.0-rc.5 实机验证；DSH 0.4.0-rc.1 为源码结构核对，未在该版本实机运行。

## 0.2.7-fork.1 — 2026-12-27（内部迭代，未单独发布）

### Added

- 新增紧凑的底栏视图切换胶囊（`c806e72`）：把视图切换从顶部全局面板列表移到收件箱与原生的侧栏底部，同时保留设置里的视图切换；覆盖宽侧栏与折叠轨道布局。

### Compatibility

- 适配 DeepSeek Harness 0.4.0-rc.1 的 `searchStream` 与 Host 版本范围（`7eb4112`）。
