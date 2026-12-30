# LexWeir Prototypes — 交互原型画廊

本仓库托管 [LexWeir](https://github.com/daivelvy/LexWeir) GitHub Issues 专用的**单文件交互式 HTML/UI 原型**，通过 GitHub Pages（启用 `.nojekyll` 原生静态直出）提供免构建在线预览，同时配合 Commit SHA 锁定的 `raw.githubusercontent.com` 链接为异步编码/评审 Agent 提供**不可变（Immutable）的界面需求基线**。

- **在线画廊首页（内置双链接 Markdown 生成器）**：https://daivelvy.github.io/lexweir-prototypes/
- **主项目仓库**：https://github.com/daivelvy/LexWeir

---

## 1. 为什么采用独立原型仓库 + 双链接基线？

LexWeir 遵循纯 **Magpie 模式**：
1. 主仓库 `docs/subsystems/*.md` 仅记录**已合入 `main` 的当前运行时真相**，严禁在主仓库落盘 `docs/rfcs/` 或未实现的界面提案草稿；
2. 复杂的桌面端（Qt 6 QML）或本地控制台交互状态机用纯文字难以穷尽边界，而静态截图又无法验证抽屉联动、表单校验、空态/报错态与企业只读锁定态；
3. 将自包含 HTML 原型发布至本仓库后，在主仓库 `agent-task` Issue 中同时附上**双链接**：
   - **在线交互预览（GitHub Pages）**：供人类 Maintainer 与 Reviewer 在浏览器秒开点按、直观确认交互细节；
   - **Agent 锁定源码基线（Commit SHA Raw URL）**：供 Issue Worker 与 PR Reviewer 直接读取特定 Commit SHA 下的完整 HTML/CSS/JS 状态机源码，避免后续原型迭代造成需求漂移。

---

## 2. 文件命名与编写红线

### 命名规范

所有原型文件统一放置在仓库根目录 `/`，采用全小写短横线命名：

```text
issue-<编号>-<短横线名称>.html
```

示例：
- `issue-51-studio.html` — Issue #51 LexWeir Studio MVP 1.0（账号池信任分级 & Agent 路由）交互原型
- `issue-61-traffic-waterfall.html` — Issue #61 实时安检流量瀑布流交互原型

### 编写与安全红线

1. **单文件自包含、零外部 CDN 依赖**：HTML、CSS、JavaScript 必须内联在同一个 `.html` 文件中，禁止引用外部 CDN 脚本、远程字体或外部图片，确保离线环境与受限沙盒均可完整解析。
2. **零真实凭证（Zero Secrets）**：严禁写入任何真实 API Key、Bearer Token、Session Cookie 或私网真实凭据；界面演示仅允许使用明显脱敏的占位掩码（如 `sk-ant-••••7f2c`、`cookie-••••882a`）。
3. **显式覆盖核心 UI 状态**：原型应可交互切换关键业务状态（正常态、加载/探活态、空态、校验阻断/报错态、Fail-Closed 断流态或企业策略只读锁定态）。

---

## 3. 一键发布流程

在本地 `/Users/dragon/code/lexweir-prototypes` 仓库中新增或更新原型后，按以下三步发布并获取锁定 SHA：

```bash
cd /Users/dragon/code/lexweir-prototypes

# 1. 放入符合命名规范的单文件原型（并同步在 index.html 登记卡片，可选）
git add .nojekyll index.html issue-<编号>-<短横线名称>.html

# 2. 提交并推送到 origin/main
git commit -m "feat(issue-<编号>): 添加 <原型简述> 交互原型"
git push origin main

# 3. 获取本次提交的 40 位完整 Commit SHA（用于锁定 Agent 源码基线）
git rev-parse HEAD
```

---

## 4. 在 LexWeir `agent-task` Issue 中粘贴双链接

通过 `bash scripts/agent/create_issue.sh` 创建 LexWeir UI 类任务卡时，在 `.github/ISSUE_TEMPLATE/agent-task.md` 的 **`## 1. 目标与背景` → `界面参考与交互状态`** 字段中，同时粘贴 **GitHub Pages 在线交互预览链接** 与 **Commit SHA 锁定的 Raw 源码链接**：

```markdown
- **界面参考与交互状态（仅 UI 任务填写，否则留空）**：
  - **交互原型（双链接基线）**：
    - **在线交互预览**：[点击打开交互原型 (`issue-<编号>-<短横线名称>.html`)](https://daivelvy.github.io/lexweir-prototypes/issue-<编号>-<短横线名称>.html)
    - **Agent 锁定源码基线**：[`raw.githubusercontent.com/.../issue-<编号>-<短横线名称>.html` @ `<7位短SHA>`](https://raw.githubusercontent.com/daivelvy/lexweir-prototypes/<40位完整_COMMIT_SHA>/issue-<编号>-<短横线名称>.html)
  - 核心状态（正常 / 加载 / 空态 / 报错态）：见原型内状态切换器与抽屉交互
```

> **提示**：你也可以直接打开画廊首页 https://daivelvy.github.io/lexweir-prototypes/ ，在内置的**「Issue 原型双链接 Markdown 生成器」**中输入文件名与 Commit SHA，一键生成并复制上述标准片段。

---

## 5. 已归档原型索引

| Issue | 原型文件 | 说明 | 在线预览 |
| :--- | :--- | :--- | :--- |
| [LexWeir#51](https://github.com/daivelvy/LexWeir/issues/51) | [`issue-51-studio.html`](./issue-51-studio.html) | LexWeir Studio Qt 6 QML 管理端 MVP 1.0（账号池信任分级 Tier 0~3 & Agent 路由接入） | [在线预览](https://daivelvy.github.io/lexweir-prototypes/issue-51-studio.html) |
