# ianustec/neura-office

⭐ 94 · MIT · 推送 2026-10-29 · [GitHub](https://github.com/ianustec/neura-office) · [官网](https://ianustec.com) · 组织维护

**为 Open WebUI 提供原生 Word/PPT/Excel 文件生成的工具套件**

由 IANUSTEC 维护的 Open WebUI 工具套件，包含三个 Python 工具文件：从 Markdown/JSON 生成可编辑的 .docx（封面、目录、信头模板）、.pptx（约 25 种版式、原生图表）、.xlsx（Excel Tables、活动公式），基于 python-docx、python-pptx、openpyxl 构建标准 OOXML 包，聊天中返回下载链接。面向自托管 AI 的团队。安装方式为从 Open WebUI 社区导入或从 GitHub 复制 .py 粘贴到 Tools，依赖由 Open WebUI 首次使用时自动安装。路线图中的 Microsoft 365 加载项（WIP）尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三个单文件 Python 工具：生成 .docx / .pptx / .xlsx，产出可编辑的 OOXML 文件
- 原生图表与样式：pptx 保留可编辑图表与约 25 种版式，xlsx 公式在打开时重算
- 支持公司信头（复用 .docx/.dotx 附件）与多种文档模板
- 兼容 Microsoft Office 与 LibreOffice/OpenOffice（pptx 在 LibreOffice 下部分差异）

## 适用场景

- 让自托管 Open WebUI 的团队在聊天中生成可交付的报告、幻灯片和工作簿
- 替代手办 Markdown 或 HTML/PDF 导出的文档产出流程
- 在企业自有基础设施上生成含信头的正式文档

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14: Today it ships as three Open WebUI
> L24: |**How it runs**|One `.py` file per tool, pasted into Open WebUI Tools. No sidecar services|
> L35: On top of chat, Open WebUI supports **Tools**: small Python plugins that give

## 星数曲线

```mermaid
xychart-beta
    title "ianustec/neura-office 星数(近 14 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 82 --> 95
    line [83, 84, 86, 87, 88, 83, 88, 89, 90, 91, 92, 93, 94, 94]
```

2026-10-28 83 → 2026-11-30 94（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b52b8879125c` · [字段定义](../../DATASET.md)*
