# GitHub Copilot 激活入口

> **工具**：GitHub Copilot（VS Code / JetBrains / GitHub.com）  
> **skill**：code-reading  
> **版本**：1.0

---

## 激活方式

### 方式一：Copilot Chat 对话激活

在 VS Code 的 Copilot Chat 面板中输入：

```
@workspace 请帮我分析这个项目的代码结构。

要求：
1. 识别系统入口和主执行流程
2. 绘制模块架构（Mermaid 格式）
3. 生成执行流 SVG 流程图（中文节点，保存为 analysis_output/flow-diagram.svg）
4. 列出至少10个关键函数（职责、输入输出、调用关系）

输出文件保存到项目根目录下的 analysis_output/ 文件夹。
请遵循此 skill 的规范：{skill_root}/skills/code-reading/SKILL.md
```

### 方式二：`.github/copilot-instructions.md` 集成

在待分析项目根目录下创建或编辑 `.github/copilot-instructions.md`，添加：

```markdown
## 代码阅读分析（Code Reading Skill）

当用户请求"分析代码"、"代码走读"或"项目架构"时，执行以下步骤：

1. 读取 `{skill_root}/skills/code-reading/SKILL.md` 获取完整规范
2. 按照 `workflows/run-analysis.md` 中的7个步骤执行
3. 在项目根目录下创建 `analysis_output/` 并生成4个必需文件
4. SVG 流程图使用中文节点，参考 `templates/svg-flow-template.md`

输出语言：中文
```

---

## Copilot 专属注意事项

1. **`@workspace` 指令**：使用 `@workspace` 前缀让 Copilot 扫描整个工作区，而不只是当前打开的文件。

2. **分步执行**：Copilot 单次回复有长度限制，建议分步执行：
   - 第一步：`@workspace 先帮我识别项目的入口文件和核心模块`
   - 第二步：`@workspace 基于刚才的分析，生成执行流分析文档 flow-analysis.md`
   - 第三步：`@workspace 将执行流转换为 SVG 流程图，保存为 analysis_output/flow-diagram.svg`
   - 第四步：`@workspace 生成模块架构思维导图 mindmap.md 和关键函数一览 functions-overview.md`

3. **SVG 生成**：Copilot 不能直接写文件，需要将生成的 SVG XML 复制粘贴到文件中，或使用 `#file` 指令：
   ```
   #file:analysis_output/flow-diagram.svg 请生成此文件的 SVG 内容
   ```

4. **上下文传递**：若分析中断，可用以下方式恢复上下文：
   ```
   @workspace 继续之前的代码分析，参考 analysis_output/flow-analysis.md 中已有内容，生成 mindmap.md
   ```

---

## 完整激活示例（VS Code Copilot Chat）

```
@workspace 

请用 code-reading skill 分析这个项目。

skill 规范文件：skills/code-reading/SKILL.md

分析参数：
- target_scope: full（全库）
- depth: normal
- output_lang: zh（中文）
- output_format: md+svg

按以下顺序输出到 analysis_output/ 目录：
1. flow-analysis.md — 执行流分析（含 Mermaid 源码）
2. flow-diagram.svg — SVG 矢量流程图（中文节点，绿色起止/蓝色处理/橙色判断）
3. mindmap.md — 模块架构思维导图
4. functions-overview.md — 关键函数一览（≥10个）

每项结论请附源文件路径和行号作为证据。
```

---

## 故障排查

| 问题 | 可能原因 | 解决方案 |
|------|----------|----------|
| Copilot 无法扫描全部文件 | 工作区文件过多 | 使用 `target_scope` 指定子目录 |
| SVG 无法直接保存 | Copilot 无写文件权限 | 复制 SVG 内容手动创建文件 |
| 输出被截断 | 单次回复长度限制 | 按"分步执行"策略拆分任务 |
| 中文乱码 | 文件编码问题 | 确保文件以 UTF-8 编码保存 |
