# Quick 工作流：快速框架理解

**目标**：在最短时间内掌握项目大方向——它是做什么的、主要有哪些模块、入口在哪里。  
**读文件上限**：≤ 5 个  
**输出**：仅 `flow-analysis.md`（精简版）  
**不生成**：mindmap、functions-overview、SVG

---

## Q1：检查是否有已有进度

读 `{repository_path}/analysis_output/.reading-state.md`：

- **文件不存在** → 全新分析，继续 Q2
- **level = quick** → 询问用户：是否重新分析，还是直接升级到 normal？
- **level = normal 或 deep** → 提示已有更完整分析，建议直接查看已有输出；若仍需重新 quick，继续 Q2

---

## Q2：关键路径发现（≤ 5 个文件）

**[并行读取]** 同时发起以下文件的读取请求，不要等第一个读完再读第二个：

1. `README.md` / `PROJECT_SUMMARY.md` / `CLAUDE.md`
2. `Makefile` / `CMakeLists.txt` / `package.json`
3. 主入口文件 `main.*` / `index.*`（最多 2 个）

**只读文件顶部和关键函数签名，不逐行阅读。达到 5 个文件立即停止。**

---

## Q3：生成 `flow-analysis.md`（精简版）

在 `analysis_output/` 下创建，包含以下 4 个章节。

> **代码引用格式**：`flow-analysis.md` 位于 `analysis_output/`，所有代码跳转链接使用 `../` 相对路径：
> - 格式：`[子目录/文件名:行号](../子目录/文件名#L行号)`
> - 示例：`[kernel/galvo_drv.c:68](../kernel/galvo_drv.c#L68)`

```markdown
# 项目快速框架：{项目名}

## 一、项目是什么
（**≤3句**：是什么、做什么、运行在什么平台）

## 二、顶层模块组成
（**≤8行**，表格格式）
| 模块/目录 | 作用 |
|-----------|------|
| ...       | ...  |

## 三、执行入口
（**≤3条**）
- 入口1：[子目录/文件名:行号](../子目录/文件名#L行号) — 说明

## 四、整体流向
（**≤3句**：数据从哪来 → 经过什么 → 到哪去）

*quick | 读取文件：{N} | {日期}*
```

---

## Q4：写入进度状态

在 `analysis_output/.reading-state.md` 写入：

```markdown
# 代码阅读进度

level: quick
completed_at: {YYYY-MM-DD}
repository_path: {path}
files_read: {N}
outputs:
  - flow-analysis.md
```

---

## Q5：输出摘要

向用户展示：
1. 项目一句话描述
2. 模块列表（表格）
3. 提示：`执行 /code-reading normal 可在此基础上进行中等深度分析`
