# 输出验收规范

> 仅在自检步骤时读取此文件。

## 各级输出文件

| 文件 | quick | normal | deep |
|------|-------|--------|------|
| `flow-analysis.md` | ✅ 精简版 | ✅ 完整版 | ✅ 增强版 |
| `mindmap.md` | ❌ | ✅ | ✅ |
| `functions-overview.md` | ❌ | ✅ ≥10函数 | ✅ 全量 |
| `flow-diagram.svg` | ❌ | ✅ | ✅ 增强 |
| `module-diagram.svg` | ❌ | ❌ | ✅ |
| `call-graph.svg` | ❌ | ❌ | ✅ |
| `.reading-state.md` | ✅ | ✅ | ✅ |

## flow-analysis.md 必须包含

- **quick**：项目说明 / 模块列表 / 入口 / 整体流向（文字）
- **normal** 追加：入口表格 / 主路径步骤序列 / 分支路径 / 错误路径 / 证据索引 / Mermaid 源码
- **deep** 追加：异步/并发路径 / 所有 `[?]` 处理结果 / 模块依赖Mermaid / 调用图Mermaid

## SVG 必须满足

- `<svg>` 根元素含 `viewBox` + `encoding="UTF-8"`
- 含箭头 marker 定义（`#arrow`）
- 所有节点有 `<text>` 标签
- 中文字体：`Microsoft YaHei, SimHei, sans-serif`
- 无 `<script>` 标签
- `call-graph.svg` 节点数 ≤ 20

## 质量门控

- 结论有源文件引用（`文件:行号`），无占位语句，术语统一
- `.reading-state.md` 的 `level` 字段与实际执行级别匹配
