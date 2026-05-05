# Deep 工作流：深度分析

**目标**：完整理解项目的所有执行路径、模块依赖和数据流，生成多张 SVG 图。  
**读文件上限**：不限（但仍遵循关键路径优先，不读无关文件）  
**输出**：
- 增强版 `flow-analysis.md`（含完整分支和不确定项解析）
- 增强版 `mindmap.md`
- 增强版 `functions-overview.md`（全量核心函数）
- `flow-diagram.svg`（主执行流，增强版）
- `module-diagram.svg`（**新**：模块依赖关系图）
- `call-graph.svg`（**新**：关键函数调用图）

---

## D1：检查已有进度

读 `{repository_path}/analysis_output/.reading-state.md`：

**情况 A：level = normal（在 normal 基础上递进）** ✅ 推荐路径
- 读取已有 4 个输出文件作为上下文
- 仅对已标记的 `[?]` 不确定项补充阅读，并追踪更深路径
- **新增读取**：之前未读的分支模块、错误处理实现、底层硬件驱动等
- 跳到 D3，跳过 D2

**情况 B：level = quick（在 quick 基础上递进）**
- 读取已有 `flow-analysis.md`
- 按 normal 流程补完 mindmap、functions，再执行 deep 的额外步骤
- 文件读取上限 ≤ 35 个

**情况 C：无进度，全新 deep 分析**
- 无上限，完整执行 D2 → D9

**情况 D：level = deep**
- 询问用户：是否重新生成？

---

## D2：深度关键路径发现（无已有进度时执行）

在 normal 的读取策略基础上，额外追踪：

- 所有 `[?]` 标记位置对应的源文件
- 错误路径的完整实现（`goto`/异常处理函数）
- 底层驱动/硬件抽象层文件
- 跨模块的回调函数和中断处理
- 数据结构定义文件（`.h` / 类定义）

---

## D3：增强 `flow-analysis.md`

> **代码跳转链接规范**：`flow-analysis.md` 位于 `analysis_output/`，所有代码引用使用 `../` 相对路径：
> - 格式：`[子目录/文件:行号](../子目录/文件#L行号)`
> - 示例：`[kernel/galvo_drv.c:68](../kernel/galvo_drv.c#L68)`

在 normal 版本基础上**追加或修订**：

- 解析所有 `[?]` 不确定项（能解析则更新，仍不确定则保留说明）
- 补充之前遗漏的分支路径
- 补充完整的错误恢复流程
- 新增章节：**异步/并发路径**（若项目存在中断、定时器、多线程等）

文件末尾新增两段 Mermaid 源码（供 D6/D7 使用）：

```markdown
*Mermaid 模块依赖图（供 module-diagram.svg 使用）：*
\`\`\`mermaid
graph LR
    A[模块A] -->|接口名| B[模块B]
    ...
\`\`\`

*Mermaid 函数调用图（供 call-graph.svg 使用）：*
\`\`\`mermaid
graph TD
    main --> func_a
    func_a --> func_b
    ...
\`\`\`
```

---

## D4：增强 `mindmap.md`

在 normal 版本基础上补充：
- 补全所有模块（包含 normal 未覆盖的次要模块）
- 外部依赖列表更新（版本号、具体用途）
- 标注模块间的数据类型（不只是调用关系）

---

## D5：增强 `functions-overview.md`

在 normal 版本基础上补充：
- 覆盖**所有**核心函数（不只是 10 个）
- 对高风险函数（错误恢复、并发操作、内存管理）添加**详细风险分析**
- 新增"函数调用链"章节：列出 3-5 条关键调用链（入口→核心函数→底层）

---

## D6：生成/更新 `flow-diagram.svg`（主执行流，增强版）

此步骤开始时才读 `templates/svg-flow-template.md`（若不在上下文中）。

在 normal 版本基础上：
- 补充 normal 遗漏的分支节点
- 新增异步/并发路径（用虚线表示）
- 调整画布高度以容纳更多节点

---

## D7：新增 `module-diagram.svg`（模块依赖关系图）

基于 D3 中的模块依赖 Mermaid，生成 SVG。

**布局规则**：
- 方向：从左到右（`graph LR`）
- 节点：矩形，按层次分列（用户层/驱动层/硬件层各一列）
- 颜色：用户空间 `#00897B`，内核驱动 `#1565C0`，硬件 `#E65100`
- 边：实线=同步调用，虚线=异步/回调
- 边标签：接口名或协议名（ioctl / SPI / PWM 等）

---

## D8：新增 `call-graph.svg`（关键函数调用图）

基于 D3 中的函数调用 Mermaid，生成 SVG。

**布局规则**：
- 方向：自顶向下
- 只展示核心调用链（≤ 20 个节点），避免图过密
- 节点：椭圆=入口函数，矩形=内部函数，六边形=系统调用/硬件接口
- 颜色按层次：应用层 `#4CAF50`，业务层 `#2196F3`，驱动层 `#9C27B0`，系统层 `#607D8B`

---

## D9：自检

- [ ] 6 个输出文件均存在（3个md + 3个svg）
- [ ] 所有代码引用使用 `[子目录/文件:行号](../子目录/文件#L行号)` 可点击格式
- [ ] 原有 `[?]` 不确定项已处理或说明原因
- [ ] 3 张 SVG 可在浏览器渲染
- [ ] `call-graph.svg` 节点数 ≤ 20

---

## D10：更新进度状态 + AAR

覆盖写入 `analysis_output/.reading-state.md`：

```markdown
# 代码阅读进度

level: deep
completed_at: {YYYY-MM-DD}
repository_path: {path}
files_read: {总N}（quick:{N1} + normal:{N2} + deep:{N3}）
outputs:
  - flow-analysis.md
  - mindmap.md
  - functions-overview.md
  - flow-diagram.svg
  - module-diagram.svg
  - call-graph.svg
unresolved:
  - [?] 仍未解析的不确定项（若有）
```

然后读 `references/aar/aar-template.md`，在 `references/aar/` 下新建复盘文件。
