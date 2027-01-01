# generalbots/generalbots

⭐ 109 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/generalbots/generalbots) · [官网](https://generalbots.org) · 组织维护 · 中文 README

**自托管办公套件与多智能体平台：替代 Microsoft 365/Google Workspace**

用 Rust 编写的自托管平台，宣称包含 80 个套件应用与 137 个后端 crate，覆盖 Chat、CRM、Mail、Docs、Sheets、Slides、Drive、Calendar、Meetings 与 RAG 等模块。AI 部分提供多机器人编排、自主任务执行、Agentic/Graph RAG、知识库摄取与自然语言查数；模型可接多家云端 API 或本地 llama.cpp。应用层以 BASIC 对话定义机器人行为，支持桌面（Tauri 封装）与移动端同一 Web 客户端。MIT 许可免费自托管，官方另提供按工作区计费的托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 80 个套件应用与 137 个后端 crate 组成的单一平台
- 多机器人编排：不同人格、工具与知识库统一于一个仪表盘
- BASIC 对话定义机器人行为，支持低代码开发
- 迁移引擎支持从 Microsoft 365/Google Workspace 清单、映射、演练与回滚

## 适用场景

- 在自有服务器或隔离网络中托管整套办公与协作应用
- 将组织文档构建为可问答的知识库并提供带引用的 RAG 检索
- 通过 WhatsApp/Teams/Telegram 等渠道部署多机器人客服与外呼
- 从 Microsoft 365 或 Google Workspace 迁移邮件、日历与文件

## 场景标签

`多智能体` `聊天机器人` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L31: General Bots is not an add-on to Big Tech's suite — it is the replacement. Same daily work (chat, files, docs, shee
> L89: Most "AI agent" tooling stops at a chat window. General Bots is the platform underneath it: an orchestration layer 
> L116: ||**AI Engine** Core Platform|LLM provider orchestration across DeepSeek, Qwen, GLM, Kimi, MiniMax, Yi or any Open

## 星数曲线

```mermaid
xychart-beta
    title "generalbots/generalbots 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2027-01-01"]
    y-axis "stars" 98 --> 110
    line [99, 100, 102, 103, 104, 105, 106, 107, 109, 109]
```

2026-12-03 99 → 2027-01-01 109（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ed3f0c7ed9d5` · [字段定义](../../DATASET.md)*
