# lewis-hui1202/WPS-AI

⭐ 115 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lewis-hui1202/WPS-AI) · [官网](https://wps-ai.llteac.cn/) · 个人维护 · 中文 README

**给 WPS Office 四大组件加 AI 助手，AI 直接读写文档**

面向 WPS Office 桌面版（文字/表格/演示/PDF）的 AI 助手加载项：统一任务窗格内通过 15 个聊天预设接入 6 种协议的模型（含 Codex OAuth、OpenAI、Anthropic、Gemini、Azure、本地 Ollama）及 8 个生图服务商；注册 200+ 工具，AI 经工具调用直接读写文档，支持修订记录、逐轮备份、Direct Write/确认执行两种模式；提供双向 MCP（服务器与客户端）、14 个内置技能；各平台安装包内置 Node.js 运行时，仅支持桌面版 WPS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 200+ 注册 AI 工具覆盖 Writer/表格/演示/PDF 四宿主，含批量操作与原生修订记录
- 15 个聊天预设 + 6 种原生协议，本地 Ollama 无需 API key
- 双向 MCP：对外暴露 WPS 工具，亦可接入外部 MCP 服务器
- 逐轮备份与变更历史，支持 Direct Write 与执行前确认两种安全模式

## 适用场景

- 在 WPS 文字里让 AI 批量排版、美化表格并保留修订痕迹
- 用自有 API key 或本地模型在 Office 内完成写作与数据分析
- 把 WPS 工具通过 MCP 暴露给 Cursor 等 IDE 里的 agent 使用
- AI 生成/编辑配图并插入文档

## 场景标签

`AI 助手` `数据分析` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L2:  A multi-host AI assistant for WPS Office — Writer, Spreadsheets, Presentation, and PDF.
> L36: |One unified TaskPane across **Writer, Spreadsheets, Presentation, and PDF** with automatic host routing and tailor

## 星数曲线

```mermaid
xychart-beta
    title "lewis-hui1202/WPS-AI 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 97 --> 116
    line [98, 99, 103, 104, 105, 106, 107, 108, 110, 112, 113, 114, 115, 115]
```

2026-12-02 98 → 2026-12-31 115（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2aa64dbeb2c3` · [字段定义](../../DATASET.md)*
