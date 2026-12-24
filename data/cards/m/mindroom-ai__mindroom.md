# mindroom-ai/mindroom

⭐ 451 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/mindroom-ai/mindroom) · [官网](https://mindroom.chat) · 组织维护

**自托管的个人/团队 AI agent 聊天平台，接任意模型**

MindRoom 让用户为日历、笔记、邮件、文档、代码等建立个人与团队 agent，每个 agent 是 Matrix 上的真实用户，可通过 MindRoom Chat、其他 Matrix 客户端或 Slack/Telegram/WhatsApp/Discord 桥接对话。每个 agent 可指定本地或云端模型，支持工具审批、沙箱执行、持久记忆（Mem0+ChromaDB）、知识库索引、定时任务与多 agent 协作。可通过 uvx 运行、macOS 原生应用或 Helm 部署到 Kubernetes。Apache 2.0 开源，可全栈自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 以 Matrix 用户身份存在，多客户端与桥接接入
- 每个 agent 可指定本地或云端模型（含 Ollama 路由）
- 持久记忆、知识图谱与 Git/文件夹 RAG 索引
- 工具审批、容器沙箱与 Matrix 端到端加密

## 适用场景

- 把日历、待办、邮件和文档接入一个可对话的个人 agent
- 团队共享 agent 处理邮件分类、周报与跨工具检索
- 用本地模型在家庭服务器上处理私密数据
- 让 agent 操作浏览器并在需要时交接控制权

## 场景标签

`多智能体` `知识库管理` `RAG` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L22: Every agent is a real user on Matrix, the open chat standard, so you talk to it in MindRoom Chat, in any other Matr
> L101: Pick a model per agent: a local one for your most personal data, a frontier one for coding. With local memory and 

## 星数曲线

```mermaid
xychart-beta
    title "mindroom-ai/mindroom 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 366 --> 458
    line [373, 395, 405, 409, 410, 411, 414, 420, 422, 424, 426, 428, 429, 431, 432, 433, 436, 441, 442, 443, 444, 446, 448, 449, 451]
```

2026-11-25 373 → 2026-12-24 451（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f4a44cd5e211` · [字段定义](../../DATASET.md)*
