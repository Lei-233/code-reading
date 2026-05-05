# Claude Code 激活入口

> **工具**：Claude Code（claude.ai/code 或 VS Code 插件）  
> **skill**：code-reading  
> **版本**：1.0

---

## 激活方式

在 Claude Code 中，将以下提示作为对话起始语发送：

```
激活 skill：code-reading
repository_path: {代码库绝对路径}
target_scope: full
depth: normal
```

或使用自然语言激活：

```
我想用 code-reading skill 分析这个项目：{代码库绝对路径}
请帮我全面阅读代码，输出执行流分析、SVG流程图、模块架构图和关键函数一览表。
```

---

## Claude Code 专属注意事项

1. **上下文读取顺序**：Claude Code 会自动读取项目中的 `CLAUDE.md`。  
   建议在待分析项目根目录下添加以下内容到 `CLAUDE.md`（若存在）：

   ```markdown
   ## 代码阅读分析（Code Reading Skill）
   分析此项目时，请加载 skill：
   `{skill_root}/skills/code-reading/SKILL.md`
   ```

2. **文件权限**：确认 Claude Code 有权写入 `analysis_output/` 目录。

3. **输出路径**：默认在代码库根目录下生成 `analysis_output/`，可在激活时指定：

   ```
   output_dir: {自定义路径}
   ```

4. **SVG 预览**：Claude Code 支持直接预览 SVG 文件，生成后可在编辑器中内联查看。

---

## 完整激活示例（Windows 路径）

```
激活 skill：code-reading

参数：
- repository_path: D:\code\lei_laser
- target_scope: full
- depth: normal
- output_lang: zh
- output_format: md+svg

请按照 skill 工作流执行完整分析，最终在 D:\code\lei_laser\analysis_output\ 下生成：
1. flow-analysis.md
2. flow-diagram.svg（中文节点，浏览器可直接打开）
3. mindmap.md
4. functions-overview.md
```

---

## 故障排查

| 问题 | 可能原因 | 解决方案 |
|------|----------|----------|
| SVG 中文乱码 | 字体未声明 | 检查 `font-family` 是否含 `Microsoft YaHei` |
| 输出目录无法创建 | 权限问题 | 手动创建 `analysis_output/` |
| Skill 未激活 | `SKILL.md` 未读取 | 明确要求 AI 读取 `SKILL.md` |
