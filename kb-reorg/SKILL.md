---
name: kb-reorg
description: 聚合整理 Obsidian 知识库：概念归位到模块、合并/拆分、更新综合理解，先出方案经确认后执行
argument-hint: [可选：聚焦的目录或概念]
disable-model-invocation: true
allowed-tools: mcp__obsidian-kb__read_note, mcp__obsidian-kb__read_multiple_notes, mcp__obsidian-kb__write_note, mcp__obsidian-kb__patch_note, mcp__obsidian-kb__move_note, mcp__obsidian-kb__search_notes, mcp__obsidian-kb__list_directory, Bash(git:*)
---

聚焦：$ARGUMENTS
KB 配置：!`cat ~/.claude/kb.conf 2>/dev/null`

根索引：
!`cat ~/.claude/kb-root/_index.md 2>/dev/null || echo "KB 未初始化，请先运行 /kb-init"`

索引是分层的：每个目录一个 `_index.md`，只登记直接下级；`*` 表示该项或其下级有变动（向上冒泡）。MCP 路径相对 KB 根。

## 步骤

1. 收集增量，**只沿带 `*` 的路径下钻**（及聚焦参数指定的目录）：
   - 每层用 `read_multiple_notes` 批量读带 `*` 的子目录 `_index.md`
   - 只读带 `*` 的概念文件；未标 `*` 的只看索引行，除非方案需要合并它
2. 生成聚合方案，**向模块靠拢**（模块 = 子系统/模块目录，如 `cxl/`、`cxl/dcd/`，深度 ≤3）：
   ```
   归位：_unsorted/<概念> → cxl/dcd/
   合并：<概念A> + <概念B> → <概念A>          （原因）
   拆分概念：<概念>（N 条）→ <新1> / <新2>    （单概念 >15 条才考虑）
   拆分目录：cxl/_index.md（N 行）→ 新子模块 cxl/<sub>/   （索引 >25 行时）
   新模块：<目录>/（含 …）
   综合理解：<概念或目录> —— 新增/修正要点（每项 ≤3 行预览）
   状态冲突：<概念> Qx 与 Qy 结论矛盾 → 建议
   ```
   **等待用户确认，可逐项接受/否决/修改；未确认不得改动任何文件。**
3. 确认后执行（**所有写操作逐个串行调用，不得并行**，并发 patch 同一文件会丢失更新）：
   1. 若 vault 是 git 仓库：`git -C <vault> add -A && git -C <vault> commit -m "kb: before reorg"`（无变更则跳过）
   2. 移动概念用 `move_note`，**不改文件名**（链接按文件名解析，移动不断链）；同时更新源、目标目录的 `_index.md`（删/加概念行），以及两条路径上祖先目录行的计数
   3. 新目录：创建其 `_index.md`（`# <路径>` + `> 范围：…` + 概念行），并在父 `_index.md` 加目录行
   4. 合并：B 的记录追加到 A；删除 B 前先 `search_notes` 查 `[[B]]` 并用 `patch_note` 改为 `[[A]]`；删除需在方案中已确认
   5. 拆分概念：写新文件，原文件改为指向新概念的简短说明或删除（同样先改链接）
   6. 更新受影响概念的 `## 综合理解`（≤8 行要点，可附一张概念级 Mermaid 图，≤20 节点，规则同 kb-add）；受影响目录的 `_overview.md`（≤10 行要点 + 可选一张模块级分层图，subgraph 对应子模块/阶段，节点用 `[[概念名]]` 对应的主题）。overview 不写入 `_index.md`
   7. 只重写受影响的 `_index.md`（不重写整棵树）：清除已处理路径上的 `*`，修正计数；根 `_index.md` 置 `pending: 0 | last-reorg: <今天>`
   8. git 仓库则再提交 `kb: reorg <日期>`
4. 汇报：执行了哪些项、跳过了哪些。

约束：只追加/移动问答记录，不改写其内容（例外：修复损坏的格式，如未闭合的代码块，需在方案中列出）（矛盾以 `⚠️` 在综合理解中标注，旧条目状态可改为 `已推翻`）。
