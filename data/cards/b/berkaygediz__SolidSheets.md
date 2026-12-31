# berkaygediz/SolidSheets

⭐ 16 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/berkaygediz/SolidSheets) · 个人维护

**面向桌面与移动端的 CSV/XLSX/XLS 电子表格编辑器**

基于 PySide6 与 NumPy 构建的跨平台电子表格编辑器，支持虚拟化稀疏网格（5 万行以上保持响应）、多工作表与跨表公式、AST 公式求值器（约 30 个函数）、200 步撤销重做、30 个内置模板、图表抽屉（含线性回归）、描述性统计对话框、PDF 导出与打印预览。提供 15 种语言界面与 7 种主题。可选 MCP 服务器、headless CLI 与本地管道监听默认关闭，需在 GUI 设置中启用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 虚拟化稀疏网格模型，5 万行以上工作表保持响应
- AST 公式求值器支持 SUM/IF/VLOOKUP 等函数及跨表引用
- 图表抽屉（线性/散点/柱状/饼图/直方图/线性回归）与统计对话框
- 可选 MCP 服务器与 headless CLI（info/convert/stats/eval/query）

## 适用场景

- 在桌面或平板上编辑 CSV/XLSX 电子表格并导出 PDF
- 用内置模板制作预算、发票、工资表等文档
- 通过 CLI 对表格文件做格式转换与汇总统计

## 场景标签

 · 领域:办公/桌面工具

## 证据(README 行号)

> L9: SolidSheets is a desktop and mobile spreadsheet editor for CSV, SSFS, SSFS64, XLSX, and XLS files, with formulas, ch
> L23: - Optional MCP server (`solidsheets mcp`), headless CLI (`info`, `convert`, `stats`, `eval`, `query`), and Meshrani

## 星数曲线

```mermaid
xychart-beta
    title "berkaygediz/SolidSheets 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-31"]
    y-axis "stars" 15 --> 18
    line [17, 16, 16]
```

2026-12-01 17 → 2026-12-31 16（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `05ccaae8324c` · [字段定义](../../DATASET.md)*
