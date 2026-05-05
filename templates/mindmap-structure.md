# 思维导图标准模板

## 用途

生成 `analysis_output/mindmap.md` 时使用此模板。  
模块树用 Mermaid `graph TD` 描述，同时提供文本树形式备用。

---

## mindmap.md 标准结构

```markdown
# {项目名} 模块架构思维导图

生成时间：{日期}
分析深度：{quick|normal|deep}
代码库路径：{repository_path}

---

## 一、模块树

### 文本树

{repository_root}/
├── {模块A}/                 # {一句话功能说明}
│   ├── {子模块A1}           # {功能}
│   └── {子模块A2}           # {功能}
├── {模块B}/                 # {一句话功能说明}
│   └── {子模块B1}           # {功能}
└── {配置/文档}              # {说明}

### Mermaid 图

\`\`\`mermaid
graph TD
    ROOT["{项目名}"] --> A["{模块A}<br/>{功能简述}"]
    ROOT --> B["{模块B}<br/>{功能简述}"]
    A --> A1["{子模块A1}"]
    A --> A2["{子模块A2}"]
    B --> B1["{子模块B1}"]

    %% 样式
    style ROOT fill:#1565C0,color:#fff,stroke:none
    style A fill:#1976D2,color:#fff,stroke:none
    style B fill:#1976D2,color:#fff,stroke:none
    style A1 fill:#42A5F5,color:#fff,stroke:none
    style A2 fill:#42A5F5,color:#fff,stroke:none
    style B1 fill:#42A5F5,color:#fff,stroke:none
\`\`\`

---

## 二、模块间调用关系

| 调用方 | 被调用方 | 接口/方式 | 说明 |
|--------|----------|-----------|------|
| {模块A} | {模块B} | {函数名/ioctl/API} | {说明} |
| {模块B} | {外部依赖} | {调用方式} | {说明} |

### Mermaid 调用关系图

\`\`\`mermaid
graph LR
    A["{调用方模块}"] -->|"{接口名}"| B["{被调用方}"]
    B -->|"{接口名}"| C["{外部依赖}"]

    style A fill:#2196F3,color:#fff,stroke:none
    style B fill:#4CAF50,color:#fff,stroke:none
    style C fill:#FF9800,color:#fff,stroke:none
\`\`\`

---

## 三、外部依赖

| 依赖项 | 类型 | 版本/说明 | 用途 |
|--------|------|-----------|------|
| {依赖名} | {库/框架/硬件/协议} | {版本} | {用途} |

---

## 四、备注与不确定项

- [?] {不确定或需进一步验证的模块关系}
- [!] {值得注意的耦合点或风险点}

---

## 五、证据索引

| 结论 | 源文件路径 | 行号 |
|------|-----------|------|
| {模块A负责XX} | `{文件路径}` | L{起}-L{止} |
```
