# Normal 工作流：中等深度分析

**目标**：理解项目的执行流程、模块架构和关键函数，生成可视化流程图。  
**读文件上限**：≤ 20 个（若在 quick 基础上递进，新增 ≤ 15 个）  
**输出**：`flow-analysis.md`（完整版）、`mindmap.md`、`functions-overview.md`、`flow-diagram.svg`

---

## N1：检查已有进度

读 `{repository_path}/analysis_output/.reading-state.md`：

**情况 A：level = quick（在 quick 基础上递进）**
- ✅ 读取已有 `flow-analysis.md` 作为上下文基础
- 新文件读取上限降至 **≤ 15 个**（已在 quick 中读过的不重复读）
- 直接跳到 N3，**跳过** N2 的入口发现（已完成）

**情况 B：无进度文件，全新分析**
- 文件读取上限 **≤ 20 个**
- 从 N2 开始

**情况 C：level = normal 或 deep**
- 提示已有同级或更深分析，询问是否重新生成

---

## N2：关键路径发现（全新时执行）

**[并行读取]** 按优先级分批同时发起读取，不要串行等待（达到上限即停）：

- **第1批（同时）**：`README.md` / `PROJECT_SUMMARY.md` + `Makefile` / `CMakeLists.txt` / `package.json`
- **第2批（同时）**：`main.*` / `index.*` + 核心模块头文件 `.h`
- **第3批（同时）**：被多处引用的核心实现文件（`*_drv.c` / `*_core.*`）

**禁止**：测试文件、第三方库、文档目录。

---

## N3：生成/更新 `flow-analysis.md`（完整版）

若已有 quick 版本：在其基础上**追加或替换**以下章节，不删除已有内容。

> **代码跳转链接规范**：`flow-analysis.md` 位于 `analysis_output/`，对上层一层为 `../`：
> - 格式：`[子目录/文件名:行号](../子目录/文件名#L行号)`
> - 示例：`[kernel/galvo_drv.c:68](../kernel/galvo_drv.c#L68)`
> - 根目录直接文件：`[main.c:10](../main.c#L10)`

```markdown
# 执行流分析：{项目名}

## 一、项目是什么
（沿用 quick 内容或完善）

## 二、顶层模块组成
（沿用 quick 内容）

## 三、系统入口
| 入口 | 跳转链接 | 说明 |
|------|-----------|------|
| 入口名 | [子目录/文件:行号](../子目录/文件#L行号) | ... |

## 四、主执行路径
1. 步骤1—[子目录/文件:行号](../子目录/文件#L行号)
2. 步骤2
...

## 五、分支路径
- 分支1：触发条件 → 处理方式—[子目录/文件:行号](../子目录/文件#L行号)

## 六、错误/异常路径
- 错误场景 → 处理方式—[子目录/文件:行号](../子目录/文件#L行号)

## 七、不确定项
- [?] 待确认的内容

## 八、证据索引
| 结论 | 跳转链接 |
|------|------|
| 结论描述 | [子目录/文件:行号](../子目录/文件#L行号) |

---
*Mermaid 执行流（供步骤 N6 转 SVG 用）：*
```mermaid
flowchart TD
    ...
```
```

---

## N4：生成 `mindmap.md`

此步骤开始时才读 `templates/mindmap-structure.md`。

包含：文本模块树（≥2层）、Mermaid 模块图、调用关系表（含接口/方式）、外部依赖表、证据索引。

---

## N5：生成 `functions-overview.md`

覆盖 ≥ 10 个核心函数，**每个函数严格控制在 6 行以内**：
- **跳转链接** / **职责**（1句）/ **输入输出** / **调用方向** / **风险点**（1句）

---

## N6：生成 `flow-diagram.svg`（**仅当用户命令含 `svg` 时执行**）

> 若命令为 `/code-reading normal`（无 svg），**跳过本步骤**直接到 N7。  
> 若命令为 `/code-reading normal svg`，执行以下步骤：

此步骤开始时才读 `templates/svg-flow-template.md`。  
复杂布局（分支≥3层）时额外读 `references/svg-generation-guide.md`。

将 N3 末尾的 Mermaid 转换为 SVG XML，写入 `flow-diagram.svg`。  
中文节点，`font-family="Microsoft YaHei, SimHei, sans-serif"`。

---

## N7：自检

- [ ] 4个输出文件均存在
- [ ] 所有代码引用使用 `[../..文件#L行号]` 可点击格式
- [ ] 无占位语句
- [ ] SVG 可在浏览器渲染

---

## N8：更新进度状态

覆盖写入 `analysis_output/.reading-state.md`：

```markdown
# 代码阅读进度

level: normal
completed_at: {YYYY-MM-DD}
repository_path: {path}
files_read: {N}（含 quick 阶段：{quick_N}）
outputs:
  - flow-analysis.md
  - mindmap.md
  - functions-overview.md
  - flow-diagram.svg
```

提示用户：`执行 /code-reading deep 可在此基础上进行深度分析并生成多张 SVG 图`
