---
name: kb-init
description: 初始化或切换 Obsidian 知识库根目录，注册 MCPVault
argument-hint: <obsidian-vault路径> [知识库子目录，默认 Kernel]
disable-model-invocation: true
allowed-tools: Bash
---

参数：$ARGUMENTS
第一个参数为 vault 路径 VAULT，第二个为子目录 DIR（缺省 `Kernel`）。缺少 VAULT 时向用户询问后再继续。

当前配置：!`cat ~/.claude/kb.conf 2>/dev/null || echo "（未初始化）"`

按顺序执行，每步失败即停止并报告：

1. 把 VAULT 转为绝对路径并检查存在；若其下没有 `.obsidian/`，提示“可能不是 Obsidian vault”，询问是否继续。
2. 记 `ROOT=$VAULT/$DIR`。`mkdir -p "$ROOT/_unsorted"`。
3. 创建分层索引（**已存在的文件绝不覆盖**）：
   - `$ROOT/_index.md`：
     ```
     pending: 0 | last-reorg: -
     <!-- 分层索引：每个目录一个 _index.md，只登记直接下级 -->
     <!-- 目录行：- <dir>/ | 范围 | 关键词 | 概念数/条数 [*] -->
     <!-- 概念行：- [[概念名]] | 范围 | 关键符号 | 条数 [*]    *=上次聚合后有变动，向上冒泡 -->
     - _unsorted/ | 待归位 | - | 0/0
     ```
   - `$ROOT/_unsorted/_index.md`：
     ```
     # _unsorted
     > 范围：尚未归入模块的概念，聚合时归位
     ```
4. 写 `~/.claude/kb.conf`（两行：`vault=<VAULT>`、`root=<ROOT>`），并 `ln -sfn "$ROOT" ~/.claude/kb-root`。
5. 注册 MCP（服务名固定 `obsidian-kb`，根目录指向 ROOT 而非整个 vault，以缩短路径、限制可写范围）：
   - `claude mcp get obsidian-kb` 若存在则先 `claude mcp remove obsidian-kb -s user`
   - `claude mcp add -s user obsidian-kb -- npx -y @bitbonsai/mcpvault@latest "$ROOT"`
6. 若 VAULT 不在 git 仓库中，询问用户是否 `git init` 并做首次提交（用于聚合前后回滚）。
7. 汇报结果，并提醒：**需要重启 Claude Code** 后 MCP 工具才可用，可用 `/mcp` 确认 `obsidian-kb` 已连接。
