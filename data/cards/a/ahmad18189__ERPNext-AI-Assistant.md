# ahmad18189/ERPNext-AI-Assistant

⭐ 11 · Python · 推送 2026-12-06 · [GitHub](https://github.com/ahmad18189/ERPNext-AI-Assistant) · [官网](https://ahmad18189.github.io/) · 个人维护 · 中文 README

**面向 ERPNext/Frappe 用户的本地桌面 AI 问答助手**

Electron + FastAPI 构建的本地桌面应用，通过 API Key/Secret 连接一个或多个 ERPNext 站点，同步 DocTypes、报表、工作台等元数据，并以 RAG 层索引 ERP 文档与知识文件；对业务问题抓取真实 ERP 数据作答，支持中英/阿拉伯语提问、聊天内生成图表，写操作默认只读并需管理员验证。需要本地运行 Python 3.11+ 后端与 Node 20 前端，目前为 MVP，定位为本地测试与受控环境使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- RAG 索引 ERPNext/HRMS/CRM 元数据与文档，回答基于真实 ERP 数据
- 支持 Ollama 本地推理与 OpenRouter、OpenAI 兼容 API 多后端
- 写操作安全层：默认只读、管理员验证、操作前确认
- 英/阿双语界面，阿拉伯语界面方向适配

## 适用场景

- 用自然语言查询 ERPNext 的项目、发票、工资等业务数据
- 在聊天中生成业务图表与摘要
- 阿拉伯语环境下的 ERP 智能问答
- 离线/本地环境下运行 AI 助手而不依赖云端模型

## 场景标签

`AI 助手` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: ERPNext AI Assistant is a local desktop AI assistant for ERPNext, Frappe, HRMS, and CRM. It connects to one or more 
> L12: - Lets users chat with ERP data in English or Arabic.
> L14: - Uses local or cloud AI providers:

## 星数曲线

```mermaid
xychart-beta
    title "ahmad18189/ERPNext-AI-Assistant 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-16 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9ae14865f53e` · [字段定义](../../DATASET.md)*
