# jhd3197/CachiBot

⭐ 23 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jhd3197/CachiBot) · [官网](https://cachibot.ai) · 个人维护

**可视化多平台 AI Agent 平台：沙箱执行与透明审计**

以 Python 包与独立二进制分发的 AI Agent 平台：终端 CLI 与 Web 仪表盘两种形态，支持创建带自定义系统提示与按机器人模型路由的专用 bot，通过 Telegram、Discord、Slack 等 7 个平台适配器部署。执行层提供 AST 风险评分的沙箱 Python、工作区隔离的文件操作与可视化审批流；知识库模块提供 PDF/DOCX 摄取、向量检索与 RAG，存储可选 SQLite 余弦相似度或 PostgreSQL+pgvector。默认安装约 36 个纯 Python 包，不含 torch/numpy。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pip install cachibot 默认仅约 36 个包，可按 extras 混合安装 server/knowledge/telegram 等
- 沙箱代码执行带 AST 风险评分（SAFE/MODERATE/DANGEROUS）与可视化审批流
- 协作房间支持 9 种响应模式（并行、链式、辩论、共识等）
- 暴露 /v1/chat/completions 兼容端点，可被 Cursor 或 VS Code 扩展当作 OpenAI 模型调用

## 适用场景

- 部署带文档知识库的客服 bot 到 Telegram 自动回答 FAQ
- 在仪表盘中查看并审批 bot 的每一步危险操作
- 搭建多 bot 协作房间做数据分析或内容生产流水线
- 本地跑 Ollama 模型无需 API key 接入 agent

## 场景标签

`聊天机器人` `RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L26:  A visual AI agent platform with full transparency. Named after the Venezuelan cachicamo (armadillo) — built to be 
> L73: CachiBot scales from a terminal command to a multi-agent platform. Build specialized bots, deploy them to any messa

## 星数曲线

```mermaid
xychart-beta
    title "jhd3197/CachiBot 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-26"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-27 22 → 2026-12-26 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `dc70b3849656` · [字段定义](../../DATASET.md)*
