# officecli/officedex

⭐ 1,067 · JavaScript · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/officecli/officedex) · [官网](https://officecli.io) · 组织维护 · 中文 README

**面向文档用户的 AI 原生桌面 Office 生成工作台**

OfficeCLI 命令行工具的官方桌面应用，通过自然语言生成 .docx/.pptx/.xlsx/.pdf 文件。机制上原生处理 OOXML 格式（不经过 HTML 中间层），带跨会话的风格记忆与多 Agent 协作（规划结构/撰写内容/处理格式），支持图片输入的视觉理解、DOCX/PPTX/XLSX/PDF 内联预览（基于 docx-preview/pdfjs-dist/xlsx）、生成过程中实时流式交互与追问。桌面与预览完全离线，文档生成需配置 LLM；OfficeCLI 引擎本身为闭源独立分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言直接生成原生 .docx/.pptx/.xlsx，输出即最终文件
- 内联预览 DOCX/PPTX/XLSX/PDF，无需安装 Office
- 自定义 LLM 配置：OpenAI 兼容协议/Anthropic/Azure/自托管，含本地模型离线生成
- 跨会话风格记忆与多 Agent 协作生成

## 适用场景

- 用一句话生成季度销售分析报告等 Word 文档
- 从内置模板快速产出项目启动、产品发布类幻灯片
- 不安装 Office 直接预览和交付办公文档
- 配置本地 Ollama/vLLM 实现完全离线的文档生成

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L83: In one sentence: **Tell it what you want — it generates Word / PPT / Excel for you.**
> L89: - ⚙️ **Run locally or hosted** — Bring your own LLM (OpenAI / Claude / self-hosted) or use the OfficeCLI hosted run
> L231: OfficeDex is the open-source desktop workspace. OfficeCLI is a separately

## 星数曲线

```mermaid
xychart-beta
    title "officecli/officedex 星数(近 14 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1055 --> 1068
    line [1056, 1057, 1058, 1059, 1060, 1061, 1062, 1063, 1062, 1063, 1065, 1066, 1067, 1067]
```

2026-11-13 1,056 → 2026-12-12 1,067（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `cd57e74330d4` · [字段定义](../../DATASET.md)*
