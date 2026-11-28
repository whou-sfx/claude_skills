---
name: kb-find
description: 在 Obsidian 知识库中检索已有的内核代码理解（按符号或概念）
argument-hint: <符号或问题>
disable-model-invocation: true
allowed-tools: mcp__obsidian-kb__read_note, mcp__obsidian-kb__read_multiple_notes, mcp__obsidian-kb__search_notes, mcp__obsidian-kb__get_note_outline, mcp__obsidian-kb__read_note_lines, Bash(grep:*)
---

检索：$ARGUMENTS

根索引：
!`cat ~/.claude/kb-root/_index.md 2>/dev/null || echo "KB 未初始化，请先运行 /kb-init"`

索引是分层的：每个目录一个 `_index.md`，只登记直接下级。MCP 路径相对 KB 根。

1. 定位 1~2 个概念：
   1. 符号快速通道：`grep -rn --include=_index.md -e <sym> ~/.claude/kb-root/`，命中概念行即得路径
   2. 未命中则从根索引逐层下钻（`read_note` 读目录 `_index.md`，≤3 层）
   3. 仍无结果用 `search_notes`（limit 5）
   模块级问题读该目录的 `_overview.md`。
2. 读取命中文件：文件较大时先 `get_note_outline` 取标题结构，再用 `read_note_lines` 只读“综合理解”和相关的 `### Q:` 段；优先依据综合理解与各条目的**结论**，问到具体流程/阶段时再引用该条目的流程图与阶段 callout。
3. 简洁回答，标注来源 `[[概念名]]` 及条目状态与 commit；若与当前代码可能不一致（commit 不同且相关代码已改），明确指出。
4. 无结果时直接说明，不要编造。只读，不修改知识库。
