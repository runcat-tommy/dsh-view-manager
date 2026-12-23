# CHANGELOG

## [0.3.0] - 2026-12-23

### 发布

- npm: `dsh-view-manager@0.3.0`
- GitHub: https://github.com/runcat-tommy/dsh-view-manager

### 变更

- **适配 DeepSeek Harness 0.3**：新增 `engines.dsh: ^0.3.0-rc.4`，四个客户端宿主 peer 更新到 0.3 线；不再声明兼容 0.1.x / 0.2.x。
- **适配会话标签新结构**：改用 DSH 0.3 的 `[data-conversation-tabs]` 容器、按标签文本匹配注册项，兼容隐藏后的标签数量不等于注册数量，并处理新的「更多会话视图」溢出菜单。仍通过公开的 `conversation.view` 注册表读取视图清单，只有宿主没有提供筛选/排序扩展点的部分继续做局部 DOM 表现层修正。

## [0.2.2] - 2026-10-16

### 🔧 修复

- **补上宿主版本要求（peer 声明）**：本包此前没有 `peerDependencies`，社区市场只能把它判为 `unknown`。市场只认三类声明——`engines.dsh`，以及 `peerDependencies` 里既在**宿主包清单**内、又匹配 `@deepseek-ai/dsh*` 的项（`dshmarket/lib/discovery-compatibility.js` 的 `deriveHostCompatibility`）；一条都没有，插件就无法声明「我支持 0.2.x」。
  - 现补 4 条，正是 `dsh.client.inject` 已声明的四个包：`@deepseek-ai/dsh-client-runtime` / `dsh-client-locale` / `dsh-client-ui-slots` / `dsh-client-ui-conversation`，范围统一为 **`^0.1.0-rc.6 || ^0.2.0-rc.1`**。
  - 为什么是两段式：只写 `^0.2.0-rc.1` 会把仍在 0.1.x 宿主上的用户判成 `incompatible`；两段式同时覆盖 `0.1.0-rc.6` / `0.1.0-rc.8` / `0.1.1-rc.2` / `0.2.0-rc.2` / `0.2.1-alpha.4`。**日后两条线若不可兼得，以 0.2.x 为准，放弃 0.1.x。**

### 📝 说明

- 运行时代码零改动：`lib/` 与 0.2.1 逐字节相同。
- 实测证据（宿主 `0.2.0-rc.2`，验收工具为仓库外的 `verify-compat.mjs`，判定直接复用 dshmarket 自己的函数）：改前 `unknown` → 改后 `compatible`；`profiles/web` 体检本插件无 peer 警告。
- 遗留（本次未动）：`dsh.marketplace` 仍是 `{"source":"github","repo":...}` 的旧写法，当前市场文档的四件套形状为 `{profiles, requiresBuildApproval, requiresRestart, manualSteps}`。

### 📦 发布

- 发布到 npmjs：`dsh-view-manager@0.2.2`

## [0.2.1] - 2026-09-14

### ✨ 新增

- 新增 `screenshots.json`：声明市场预览图（中文界面 / 英文界面各一张），供插件市场详情页展示

### 🔧 修复

- 修正本文件 `0.2.0` 条目的日期：占位符 `2025-01-XX` → `2026-09-01`（与 git 提交历史一致）

### 📦 发布

- 发布到 npmjs：`dsh-view-manager@0.2.1`

## [0.2.0] - 2026-09-01

### ✨ 新增

- **更新提醒**：自动检查 npm 上的最新版本，发现新版时在「⚙ 逃咪-视图管理」按钮上显示红点角标，管理面板顶部显示更新卡片
  - 「立即更新」：展示将执行的命令并确认后执行 `dsh plugin --profile web update dsh-view-manager`
  - 「忽略本版本」：该版本不再提醒（localStorage 记录，可「恢复提醒」）
  - 「稍后」：收起卡片，不打扰
  - 更新后自动验证版本号，成功则提示重启 Web UI 生效
  - 本地开发模式（link/file 源）自动禁用更新按钮并说明原因
  - 检查失败静默处理，不打扰用户；面板内可手动「检查更新」
- 插件已发布到 npm（`dsh plugin --profile web add dsh-view-manager` 直接安装）

### 🔧 修复

- `package.json` 的 `repository.url` 修正为 https://github.com/runcat-tommy/dsh-view-manager

### 📦 发布

- 发布到 npmjs：`dsh-view-manager@0.2.0`
