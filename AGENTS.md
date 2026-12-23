# AGENTS.md — 协作与提交约定

本仓库由多个 agent 与人工共同维护。**任何改动（包括 AI 生成的改动）都按本文件提交**，这样 `git log` 能看出每条改动的来源。

## 提交信息格式（强制）

```
<type>: <一句话说明>

- 改动点 1
- 改动点 2

Agent: <你的 agent 名称>
Scope: <改动的文件 + 区块>
```

- `type` 取 `feat` / `fix` / `style` / `refactor` / `docs` / `chore`，标题用中文、不加句号。
- **`Agent:` 行必须存在**，写你实际的身份（如 `doubao-cli`、`claude-code`、`codex`）。同一 agent 的多次提交保持同名，不要换着写。
- `Scope:` 写清动到的文件和区块，方便回滚时定位。
- 一次需求一个提交，不要把无关改动混进来。

示例：

```
fix: 多个邮箱改为右端对齐

- 封面联系方式改为每行独立块并整体右对齐
- 去掉上一版的弹性左对齐布局

Agent: doubao-cli
Scope: index.html 封面联系方式渲染与样式
```

## 硬性约束

- 项目是单文件应用 `index.html`（无框架、无构建、零依赖），双击即可运行。
- `const ASSETS = {...}`（内联 base64 素材，单行约 580 KB）**禁止格式化、重排或整行重写**，只能精确替换目标片段，否则文件会被写坏或体积翻倍。
- 不改动别人的未提交改动；不 `amend`、不 `rebase`、不 force push 既有提交。
- **禁止用旧副本整文件覆盖 `index.html`。** 每次编辑都以工作区当前文件为准（先 `git pull`，再基于最新内容改），否则会把别人已经合成的改动整体冲掉——2026-12-23 就因为拿旧版本覆盖，白底封面/多邮箱/可变 KPI 三项已上线的改动全部丢失。
- 提交前确认 `git diff` 只包含本次需求涉及的行。

## 提交前自检

1. 页面能正常打开，4 页预览渲染正常（可用无头浏览器截图核对）。
2. 导出独立 HTML / 打印 PDF 的样式同步（两者复用同一份 `<style>`）。
3. JSON 导入导出不报错。

## 提交信息钩子

仓库自带 `.githooks/commit-msg`：提交信息缺少 `Agent:` 尾注会被**拒绝**；标题不合 `<type>: ...` 格式或缺少 `Scope:` 只会打印提示、不拦截。**新克隆需执行一次**：

```
git config core.hooksPath .githooks
```

（GitHub Desktop 通过 libgit2 提交，不执行 git hooks，所以只对命令行提交生效。需要绕过时用 `git commit --no-verify`。）

## 能执行命令的 agent：自己提交并推送

如果 agent 在仓库目录里执行终端命令的权限（Gemini CLI、Antigravity 的 agent 模式等都算），**不要**把提交留给人工，做完直接自己提交推送：

1. `git add <本次改动的文件>`，只添加自己改过的文件；不要用 `git add -A` 或 `git add .`，以免把别人的未提交改动、临时截图带进来。
2. 按上面的格式写提交信息（`<type>: <中文说明>`、改动点、`Agent:`、`Scope:` 四段齐全）。
3. `git push origin main`。

推送凭据已存在 Windows 凭据管理器（目标 `git:https://github.com`），push 时不需要再输账号或令牌。若报 401/403，说明 GitHub Desktop 的授权失效了，**停下来告诉 Geallier 重新登录 Desktop**，不要自行切换账号或改远端地址。

## 不直接提交的 agent（由人工粘贴提交信息）

有些 agent 只输出改动总结，由人工在 GitHub Desktop 里提交。这种情况下，agent 的输出**必须本身就是可直接粘贴的完整 commit message**：按上面的格式，`Agent:` 写自己的名字，不要只给 summary/description，也不要加「以下是提交信息」之类的包装文字。人工粘贴后直接提交即可，不需要再补尾注。