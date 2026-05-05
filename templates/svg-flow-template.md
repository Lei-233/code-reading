# SVG 流程图骨架模板

> 此文件仅在步骤 5 生成 SVG 时读取。
>
> ⚠️ **写入 `.svg` 文件时严禁包裹 `<![CDATA[...]]>`**，直接写 XML 内容，第一行必须是 `<?xml version="1.0" encoding="UTF-8"?>`。

## 标准骨架

```xml
<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" width="660" height="{总高度}" viewBox="0 0 660 {总高度}">
  <defs>
    <marker id="arrow" markerWidth="10" markerHeight="7" refX="10" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#555"/>
    </marker>
    <marker id="arrow-error" markerWidth="10" markerHeight="7" refX="10" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#F44336"/>
    </marker>
  </defs>
  <rect width="660" height="{总高度}" fill="#FAFAFA" rx="8"/>
  <!-- 标题 -->
  <text x="330" y="36" text-anchor="middle"
        font-family="Microsoft YaHei, SimHei, sans-serif" font-size="16" font-weight="bold" fill="#212121">
    {项目名} 执行流程图
  </text>
  <!-- 图例（固定，复制即用） -->
  <g transform="translate(20,50)">
    <ellipse cx="16" cy="10" rx="16" ry="10" fill="#4CAF50"/><text x="38" y="14" font-family="Microsoft YaHei,sans-serif" font-size="11" fill="#555">起止点</text>
    <rect x="80" y="2" width="40" height="18" rx="4" fill="#2196F3"/><text x="128" y="14" font-family="Microsoft YaHei,sans-serif" font-size="11" fill="#555">处理步骤</text>
    <polygon points="200,0 220,9 200,18 180,9" fill="#FF9800"/><text x="228" y="14" font-family="Microsoft YaHei,sans-serif" font-size="11" fill="#555">判断</text>
    <rect x="300" y="2" width="40" height="18" rx="4" fill="#F44336"/><text x="348" y="14" font-family="Microsoft YaHei,sans-serif" font-size="11" fill="#555">错误</text>
  </g>
  <!-- ===== 节点和连线从这里开始 ===== -->
</svg>
```

## 节点速查

| 类型 | 元素 | 颜色 | 尺寸 |
|------|------|------|------|
| 起止（椭圆） | `<ellipse cx cy rx="80" ry="25">` | `#4CAF50` | — |
| 处理（矩形） | `<rect x y width="180" height="50" rx="6">` | `#2196F3` | 180×50 |
| 判断（菱形） | `<polygon points="cx,cy-30 cx+60,cy cx,cy+30 cx-60,cy">` | `#FF9800` | ±60×±30 |
| 错误（矩形） | 同处理 | `#F44336` | 180×50 |

## 布局规则

- 主干 X 中心 = 330，起始 Y = 90
- 节点纵向间距 = 90px（底边到下一节点顶边）
- 分支横向偏移 = ±200px
- 总高度 = 80 + 90 + 节点数×90 + 60

## 文字写法

```xml
<text x="{cx}" y="{cy+5}" text-anchor="middle"
      font-family="Microsoft YaHei, SimHei, sans-serif" font-size="13" fill="white">
  节点文字
</text>
```

**双行文字**：第一行 `y=cy-4`，第二行 `y=cy+12`，`font-size="12"`。

## 箭头连线

```xml
<!-- 直线 -->
<line x1="{源底}" y1="{y1}" x2="{目标顶}" y2="{y2}" stroke="#555" stroke-width="1.5" marker-end="url(#arrow)"/>
<!-- 折线（分支） -->
<path d="M {x1} {y1} L {xm} {ym} L {x2} {y2}" fill="none" stroke="#555" stroke-width="1.5" marker-end="url(#arrow)"/>
```

节点连接点：矩形顶/底=(cx, y) 或 (cx, y+50)；椭圆顶/底=(cx, cy±25)；菱形顶/底=(cx, cy±30)。
