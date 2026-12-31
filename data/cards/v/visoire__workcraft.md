# visoire/workcraft

⭐ 14 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/visoire/workcraft) · [官网](https://workcraft.cc/) · 组织维护 · 中文 README

**本地优先的文档/表格/幻灯/PDF 一体化工作台，内置可私有部署的 AI 助手**

单窗口工作台，将文档（.docx/.odt/.md）、表格（.xlsx/.csv）、幻灯（.pptx）、PDF 与照片、视频、音频、3D/CAD 等 44 个开源应用组织为多个工作区，文件存于用户自有文件夹，应用以 WebAssembly 在浏览器或本地运行。AI 助手通过 MCP 读写文件、执行步骤可检查可撤销，模型可走 Ollama 本地运行或自带 API key，支持 Team 多智能体模式、本地审计日志与语音输入。当前为 alpha（0.1.0-alpha.7），无稳定版，设置与数据格式可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 助手经 MCP 读写表格/文档/幻灯/PDF，每步可检查、可撤销
- 支持 Ollama 本地模型与 Local-only 模式，无账号、无遥测、无 CDN
- 自带 key 可接 Claude、ChatGPT、Gemini、DeepSeek、Groq、OpenRouter 等 OpenAI 兼容端点
- Team 模式下 supervisor/worker 多智能体协作，支持 human in the loop

## 适用场景

- 在单一本地工作区里写报告、做表格、改幻灯并处理 PDF
- 不希望文件离开本机，用 Ollama 本地模型驱动 AI 助手
- 让多个 agent 分工协作处理同一项目的文件
- 让 Cursor、Claude Code 等 MCP 客户端直接操作自己的项目文件

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L31: Developers have long had editors where code, a terminal and the file tree sit side by side in one window. Everyone 
> L38: |**AI built in**|An assistant that reads and edits your files in every app of the workspace (it has a specialist fo
> L76: The four office panels are the open-source apps WordCraft, GridCraft, DeckCraft and PdfCraft, running as WebAssembl

## 星数曲线

```mermaid
xychart-beta
    title "visoire/workcraft 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-31"]
    y-axis "stars" 6 --> 15
    line [7, 8, 9, 10, 11, 12, 13, 14, 14]
```

2026-11-29 7 → 2026-12-31 14（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a04b90c1467e` · [字段定义](../../DATASET.md)*
