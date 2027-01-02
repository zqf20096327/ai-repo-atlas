# OpenDocBot/OpenDocBot

⭐ 22 · TypeScript · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/OpenDocBot/OpenDocBot) · [官网](https://opendocbot.com/) · 组织维护 · 中文 README

**M365 内运行的客户端 Office AI agent 插件，可自选模型提供商**

面向 Microsoft 365（Word/Excel/PowerPoint 桌面与网页版）的 Office 加载项型 AI agent：在文档内读取、写入、分析内容、生成公式、自动排版表格与生成幻灯片。核心机制包括 BYOK 自选提供商（含 Ollama 本地离线路径）、任务执行前的人工审批、受限页内沙盒运行 Office.js 代码片段，以及只添加批注的 Suggestion 模式。支持从 Microsoft Marketplace 安装或自托管；个人与 30 人以下团队免费，更大规模需商业授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个加载项覆盖 Word/Excel/PowerPoint，桌面与网页版支持
- 可接入 OpenAI/Anthropic/Gemini/DeepSeek/Ollama 等或任意 OpenAI 兼容 API
- 模型操作文档前需人工审批，并提供只读 Suggestion 模式
- 支持自托管并配置 OIDC SSO 与统一提供商管理配置

## 适用场景

- 在 Word/Excel/PPT 里直接让 AI 生成公式、排版表格、做幻灯片
- 用本地 Ollama 离线处理文档，数据不出本机
- 企业自托管并为全员统一配置 AI 提供商与 SSO 登录

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  The Office AI agent you can actually trust Client-side, provider-agnostic, and fully auditable. No lock-in. No hidd
> L17: - **Universal Office Suite Integration**: One add-in for Word, Excel, and PowerPoint. Read, write, analyze content,
> L18: - **Provider Freedom & Zero Lock-In**: Connect to OpenAI, Anthropic, Gemini, DeepSeek, Ollama, OpenRouter, OpenCode

## 星数曲线

```mermaid
xychart-beta
    title "OpenDocBot/OpenDocBot 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 23
    line [13, 14, 15, 16, 17, 18, 19, 20, 22, 22]
```

2026-12-04 13 → 2027-01-02 22（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9e5b995175ae` · [字段定义](../../DATASET.md)*
