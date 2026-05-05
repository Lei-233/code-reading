# 钩子：SessionStart（会话启动）

## 用途

在每次代码分析会话开始时，确保 skill 导航和核心规则已加载到执行上下文，并验证/创建目标代码库中的必要目录结构。

## 触发时机

- 新的分析会话开始时
- 会话上下文可能被清空或压缩后（例如执行 `/clear` 之后）

---

## 执行步骤

以下步骤使用 `{repository_path}` 作为变量，指代用户提供的代码库路径。

### 1. 验证代码库可访问性

```powershell
$repo = '{repository_path}'
if (-not (Test-Path $repo)) {
    Write-Error "代码库路径不存在或不可访问：$repo"
    exit 1
}
Write-Host "✅ 代码库可访问：$repo"
```

### 2. 确认 skill 导航入口可用

检查执行上下文中是否已加载 `SKILL.md`。如未加载，提示用户或自动读取：

```
读取路径：{skill_root}/SKILL.md
```

### 3. 创建/验证输出目录

```powershell
$out = Join-Path $repo 'analysis_output'
if (-not (Test-Path $out)) {
    New-Item -ItemType Directory -Path $out | Out-Null
    Write-Host "✅ 已创建输出目录：$out"
} else {
    Write-Host "ℹ️  输出目录已存在：$out"
    # 检查是否有先前输出，询问是否备份
    $existing = Get-ChildItem $out -File
    if ($existing.Count -gt 0) {
        Write-Host "⚠️  发现先前输出（$($existing.Count) 个文件），是否备份？(y/n)"
        # 若自动化场景，默认覆盖；交互场景等待用户确认
    }
}
```

### 4. 创建/验证 AAR 目录

```powershell
$aar = Join-Path (Split-Path $repo -Parent) 'skills\code-reading\references\aar'
if (-not (Test-Path $aar)) {
    New-Item -ItemType Directory -Path $aar | Out-Null
}
```

---

## 备份策略（可选）

若需保留历史输出：

```powershell
$timestamp = Get-Date -Format 'yyyyMMdd_HHmmss'
$backup = Join-Path $out "backup_$timestamp"
New-Item -ItemType Directory -Path $backup | Out-Null
Get-ChildItem $out -File | Move-Item -Destination $backup
Write-Host "✅ 历史输出已备份至：$backup"
```

---

## 注意事项

- SessionStart 只执行轻量检查，不做长时间任务
- 若 agent 环境无法访问本地磁盘，切换到手动上传模式
- 路径中的 `{repository_path}` 在实际运行时替换为真实路径

---

## 交付物

- 本钩子文档（用于 AI 读取执行）
- 可选：`hooks/scripts/session-start.ps1`（本地 CI 触发用）