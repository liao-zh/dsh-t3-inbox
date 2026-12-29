# dsh-t3-inbox · 个人 fork 说明

本仓库是上游 [tungloong/dsh-t3-inbox](https://github.com/tungloong/dsh-t3-inbox) 的个人 fork，用于长期跟进 DSH 兼容性并保留个人改动。

- 上游基线：`v0.2.7`（`0fcaf5d`）
- 当前版本：`0.2.7-fork.3`（见 [package.json](package.json)）
- 活跃分支：`fork-main`
- 个人 fork：<https://github.com/liao-zh/dsh-t3-inbox>

## 安装与使用

本 fork **不发布到 npm / dshmarket**；dshmarket 或 npm 上的 `dsh-t3-inbox` 是上游版本，不包含本 fork 的改动。

当前通过 DSH profile 的 `link:` 挂载本地目录：

```json
"dsh-t3-inbox": "link:C:/Users/liaoz/Documents/interests/development/dsh-plugins/dsh-t3-inbox"
```

上游的插件市场安装方式、完整功能说明与截图仍见 [README.md](README.md) / [README.zh.md](README.zh.md)。

## 本 fork 的改动

- **底栏视图切换胶囊**：原生工作区侧栏与收件箱侧栏底部提供「收件箱 / 工作区」切换按钮；宽侧栏下原生工作区的切换按钮与账号/设置触发行共享最底行，56px 折叠轨道保持上下堆叠图标。
- **中性灰切换按钮样式**：与宿主控件尺寸一致，自动适配浅色 / 深色主题；收件箱底栏保持左下角仅设置按钮。
- **项目缩写徽标字体**：跟随 DSH 的 `--dsw-font-family`，移除会拉伸窄字母的 SVG `textLength`。
- **修复视图切换报错**：在 DSH 客户端 Cordis 代理下改用声明式 `ctx.inject` 捕获 `uiSession.sessionStatus` 与 `pendingInteractions`。
- **DSH 0.4.0-rc.1 适配**：`sessions.searchStream` 分页帧（`matches` / `done`）适配，无 `searchStream` 时回退 `sessions.search`。
- **DSH 0.4.0-rc.2 兼容性核对**：源码层 + 运行版实机核对通过，无需改代码或声明（见 [notes/版本敏感点.md](notes/版本敏感点.md)）。

完整改动与验证记录见 [changelog-fork.md](changelog-fork.md)。

## 分支与远端策略

| 远端 | 地址 | 用途 |
|---|---|---|
| `origin` | <https://github.com/liao-zh/dsh-t3-inbox.git> | 个人 fork，推送目标 |
| `upstream` | <https://github.com/tungloong/dsh-t3-inbox.git> | 上游原仓库，只 fetch，不推送 |

| 分支 | 跟踪 | 用途 |
|---|---|---|
| `main` | `upstream/main` | 保持与上游一致，不承载个人改动 |
| `fork-main` | `origin/fork-main`（首次 `push -u` 后建立） | 个人长期开发分支，本 fork 的改动都在这里 |

常用命令：

```powershell
# 同步上游并把自己的分支 rebase 到上游最新
git fetch upstream
git rebase upstream/main fork-main

# 首次推送个人分支
git push -u origin fork-main

# 如需让 fork 的 main 显式对齐上游（fast-forward）
git switch main
git merge --ff-only upstream/main
git push origin main
```

## DSH 版本维护

- 本插件的上游契约表与每轮核对记录：[notes/版本敏感点.md](notes/版本敏感点.md)
- DSH 升级后的检查流程（工作区级规范）：`../notes/规范-DSH升级检查流程.md`
- 上游更新频率低，DSH 兼容主要靠本 fork 自己跟进；每次升级检查时顺带看上游 releases / tags，有新版本再评估是否 rebase。

## 验证

```powershell
# 语法检查（7 个 JS 文件）
node --check index.js; node --check client.js; node --check typert.js
node --check lib/model.js; node --check lib/schemas.js; node --check lib/git-branch.js; node --check lib/snooze-presets.js

# 自带测试（7 个测试文件；PowerShell 下不要直接用 npm test 的 NODE_OPTIONS 单引号写法）
node --test-timeout=10000 --test
```
