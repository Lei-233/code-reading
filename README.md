# code-reading

代码阅读与分析技能，专为 AI 编码助手设计的结构化代码库理解工具。支持逐级递进，后一级以前一级结果为基础，避免重复工作。

## 三个深度级别

| 级别 | 命令 | 耗时 | 读文件上限 | 输出 |
|------|------|------|-----------|------|
| **Quick** | `/code-reading quick` | ~1 分钟 | ≤ 5 个 | `flow-analysis.md`（精简版） |
| **Normal** | `/code-reading normal` | ~3 分钟 | ≤ 20 个 | 4 个文件：flow-analysis、mindmap、functions-overview、flow-diagram（可选 SVG） |
| **Deep** | `/code-reading deep` | ~8 分钟 | 不限 | 6 个文件：3 个 md + 3 张 SVG 图 |

## 递进机制

```
quick  →  normal  →  deep
  │          │         │
  精简版     完整版     增强版 + 多张 SVG
```

每级完成后写入 `analysis_output/.reading-state.md`，下一级自动复用已有结果，仅补充缺失内容。

## 使用方式

```bash
# 快速了解项目框架
/code-reading quick /path/to/project

# 中等深度：执行流 + 模块结构 + 函数清单
/code-reading normal /path/to/project

# 含 SVG 流程图（normal/deep 可用）
/code-reading normal /path/to/project svg

# 深度分析：完整的模块依赖图 + 函数调用图
/code-reading deep /path/to/project
```

## 输出文件结构

```
{项目目录}/
└── analysis_output/
    ├── .reading-state.md      # 进度文件
    ├── flow-analysis.md       # 执行流分析
    ├── mindmap.md             # 模块思维导图
    ├── functions-overview.md  # 核心函数清单
    ├── flow-diagram.svg       # 主执行流图（normal/deep）
    ├── module-diagram.svg     # 模块依赖图（deep）
    └── call-graph.svg         # 函数调用图（deep）
```

## 关键特性

- **并行读取**：workflow 中标注的步骤同时发起文件读取，不串行等待
- **进度复用**：逐级递进，后续级别直接基于前一级输出补充
- **代码引用**：所有结论附带 `[目录/文件:行号](../目录/文件#L行号)` 可点击跳转
- **SVG 按需生成**：默认不生成 SVG；命令末尾追加 `svg` 才触发
- **字数受控**：各章节有字数上限，不展开不必要的细节

## 文件导航

```
code-reading/
├── SKILL.md                    # 技能入口与路由
├── workflows/
│   ├── quick.md                # Quick 级别工作流
│   ├── normal.md               # Normal 级别工作流
│   ├── deep.md                 # Deep 级别工作流
│   └── run-analysis.md         # 分析执行脚本
├── templates/
│   ├── analysis-structure.md   # 分析结构模板
│   ├── mindmap-structure.md    # 思维导图模板
│   └── svg-flow-template.md    # SVG 流程图模板
├── references/
│   ├── svg-generation-guide.md # SVG 生成指南
│   ├── common-pitfalls.md      # 常见问题
│   └── aar/                    # 复盘记录
├── rules/
│   └── output-spec.md          # 输出规范
├── hooks/                      # 生命周期钩子
└── thin-shell/                 # 入口适配层
```
