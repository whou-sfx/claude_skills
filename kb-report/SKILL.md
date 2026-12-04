---
name: kb-report
description: 以指定文档为主轴、以 kb 笔记为依据，经大纲确认后生成系统架构梳理 markdown 报告
argument-hint: <输入文件> [额外概念或目录...]
disable-model-invocation: true
allowed-tools: Read, Write, Bash(grep:*), Bash(git:*), Bash(sed:*), Bash(awk:*), Bash(find:*), mcp__obsidian-kb__read_note, mcp__obsidian-kb__read_multiple_notes, mcp__obsidian-kb__get_note_outline, mcp__obsidian-kb__read_note_lines, mcp__obsidian-kb__search_notes
---

参数：$ARGUMENTS
第一个参数为输入文件 INPUT（缺失则询问）；其余为强制纳入的概念名或 KB 目录。

KB 配置：!`cat ~/.claude/kb.conf 2>/dev/null || echo "KB 未初始化，请先运行 /kb-init"`
内核树：!`pwd` @ !`git rev-parse --short HEAD 2>/dev/null || echo "非 git 目录"` !`git branch --show-current 2>/dev/null || true`

根索引：
!`cat ~/.claude/kb-root/_index.md 2>/dev/null`

## 输出约定
- 输出到 INPUT 同目录，文件名 `<INPUT 去扩展名>.arch.md`。
- 若 vault 的 CLAUDE.md 规定 `raw/` 只读：本命令是用户授权的例外，**只允许新建/覆盖这一个 `*.arch.md`**，不得修改 INPUT 或任何其他文件（包括笔记、索引、wiki、log）。
- 报告以 INPUT 的阶段结构为主轴；笔记只提供内核内部细节，不决定报告结构。

## 阶段 A：准备（不读笔记正文）

1. `Read` 读 INPUT 全文，提取：
   - 阶段骨架：章节/步骤（如 0 decoder commit → 1 rescan → 2 extent add …）
   - 符号：函数、结构体、sysfs 属性、关键 dmesg 文本
2. 候选笔记（只用 grep，不读正文）：
   - 概念级：`grep -rn --include=_index.md -e <sym1> -e <sym2> … ~/.claude/kb-root/`
   - 条目级：按 `### Q:` 段统计符号命中行数
     ```
     awk -v pat='<sym1>|<sym2>|…' '/^### Q:/{q=FILENAME" :: "$0} q && $0 ~ pat {c[q]++} END{for(k in c) print c[k]"\t"k}' $(find -L ~/.claude/kb-root/ -name '*.md' ! -name '_*') | sort -rn
     ```
   - 参数中额外指定的概念/目录强制纳入
3. 内核树判断：当前目录存在 `drivers/` 且是 git 仓库才做代码核实，否则在方案中注明“跳过核实”。
4. 输出大纲方案，**等待用户确认，未确认不得继续**：
   ```
   输出：<路径>/<名>.arch.md（新建 | 已存在→将覆盖）
   引用笔记：
     [x] [[概念名]] Q<n> <问题摘要>（状态）—— 命中 N 行
     [ ] [[概念名]] Q<n> …（命中少，默认不选）
   报告大纲：INPUT 阶段 ↔ 笔记
     <阶段> ↔ [[概念名]] Q<n> | （无覆盖）
   覆盖缺口：<INPUT 中没有笔记覆盖的阶段/机制>
   内核树：<cwd> @ <commit> | 跳过核实（原因）
   ```
   用户可回复：确认 / 增删笔记 / 调整大纲。

## 阶段 B：生成

5. 读选中条目：对每个概念文件先 `get_note_outline`，再用 `read_note_lines` 只读“综合理解”和选中的 `### Q:` 段。
6. 交叉核对，列出待核实项：(a) INPUT 与笔记矛盾的断言；(b) 报告用到的、来自状态为 `推测` 条目的关键断言；(c) INPUT 中引用具体函数行为的断言（如“某函数不处理某情况”）。
   在内核树中 `grep -n` 定位函数、`sed -n` 读相关片段核实，标记 ✅ 确认 / ❌ 不符（写出正确说法）/ ⚠️ 无法确认。只读需要的片段，不通读文件。
7. 按“报告模板”生成。
8. 自检：代码块成对闭合；Mermaid 标签全部带引号、每图 ≤ 约 20 节点；不写行号；每个阶段有来源标注；不臆造 INPUT 和笔记都没有的阶段（缺失写进覆盖缺口）。
9. 输出文件已存在时：先 `Read` 旧文件，列出主要差异（新增/删除章节、核实结果变化），**确认后**再覆盖。
10. `Write` 写入。回复：输出路径、引用笔记数、核实统计（✅/❌/⚠️）、覆盖缺口列表，并建议对缺口用 `/kb-add`。

## 报告模板

`````
---
type: arch-report
source_file: <INPUT 相对 vault 的路径>
notes: [<概念名>#Q<n>, ...]
kernel_commit: <commit>
created: <日期>
---
# <主题> 系统架构梳理

> 依据：〔doc〕[[<INPUT 文件名>]] · 〔kb〕N 条笔记 · 〔code〕<commit>
> 可信度：✅ X 项已核实 · ⚠️ Y 项未核实/推测 · ❌ Z 项冲突已裁决

## 0. 摘要
- <5~8 条：这个系统由哪些层组成、主流程、最关键的约束与坑>

## 1. 架构分层总览
```mermaid
flowchart TD
  subgraph U["用户态 / FM 工具"]
  end
  subgraph K1["cxl_pci"]
  end
  ...
```
<subgraph 按层：用户态/FM → 驱动/core 各模块 → 总线/上层子系统 → 设备；连线标注触发方式：sysfs、中断、notify、probe>

## 2. 核心对象与关系
```mermaid
flowchart LR
  ...
```
| 对象 | 结构体 | sysfs 名 | 创建者（函数） | 来源 |
|---|---|---|---|---|

## 3. 端到端流程
### 3.<n> <INPUT 中的阶段名>
- 操作：<命令要点>〔doc〕
- 内核路径：

```mermaid
sequenceDiagram
  ...
```

> [!abstract]- 内核细节
> - 调用链：`a` → `b` → `c`
> - 数据：…
> - 检查：…
> - 产出：…
> - 来源：〔[[概念名]]〕〔code✅〕

> [!tip]- 检查点
> - dmesg / sysfs 预期〔doc〕

> [!warning]- 易错点
> - …

## 4. 生命周期 / 状态机
```mermaid
stateDiagram-v2
  ...
```

## 5. 失败模式速查
| 现象 | 原因 | 相关函数 | 来源 |
|---|---|---|---|

## 6. 疑点与已知问题
| 问题 | 来源 | 核实 |
|---|---|---|

## 7. 覆盖缺口 / 待学习问题
- [ ] <问题> —— 建议 /kb-add

## 附：核实记录
| 断言 | 来源 | 结果 | 依据（函数名） |
|---|---|---|---|
`````

**选图规则**（同 kb-add）：初始化/probe 链用 `flowchart TD` + subgraph；跨层交互、异步事件用 `sequenceDiagram`；生命周期用 `stateDiagram-v2`；对象关系用 `flowchart LR`。

**内容规则**
- 以函数/结构体名为锚，不写行号；命令与 dmesg 文本可原样引用
- 来源标注：〔doc〕INPUT、〔[[概念名]]〕kb 笔记、〔code✅〕已核实；未核实的笔记断言标 〔[[概念名]]·推测〕
- INPUT 与代码不符时以代码为准，并在“疑点”与“核实记录”中注明
- 语言跟随 INPUT 与用户（中文叙述，标识符保持原样）
