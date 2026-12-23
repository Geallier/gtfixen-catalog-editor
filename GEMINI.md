# GEMINI.md

本仓库的协作与提交规则见 `AGENTS.md`，开工前先读一遍并遵守（特别是 base64 素材长行不能重排、不改别人的未提交改动）。

## 你在这里的提交方式

你不会直接执行 git 提交，改动由人工在 GitHub Desktop 里粘贴提交。因此每次任务收尾时：

1. 不要只写 summary / description，也不要加「以下是提交信息」这类前后缀；
2. 直接输出一段可整段粘贴进 GitHub Desktop 提交框的 commit message，格式按 `AGENTS.md`：

```
<type>: <一句中文说明>

- 改动点 1
- 改动点 2

Agent: Gemini
Scope: <文件 + 区块>
```

3. `Agent:` 固定写 `Gemini`，`Scope:` 写清改到的文件和区块。