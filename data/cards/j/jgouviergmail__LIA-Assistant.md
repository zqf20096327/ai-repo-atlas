# jgouviergmail/LIA-Assistant

⭐ 87 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/jgouviergmail/LIA-Assistant) · [官网](https://lia.jeyswork.com) · 个人维护

**自托管的个人 AI 助手：记忆、日程与工具一手掌控**

面向个人与家庭的自托管 AI 助手平台，以 Docker Compose 安装在用户自己的服务器上，聚合邮件、会议纪要与待办承诺，辅助准备下一步行动。机制上采用 LangChain/LangGraph 编排、四层长期记忆（规则/持久事实/消退事实/历史）与个人日志分层，人工操作界面在需要时按需调用模型。安装器要求 Anthropic 与 DeepSeek 密钥，Gemini 密钥为可选（记忆检索与语义搜索）；托管与连接的服务可能产生费用，软件本体为 AGPL v3 免费开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60+ 功能模块，AGPL v3 自托管平台
- 四层长期记忆与第一人称分层日志（ADR-415/088）
- 引导式 install.sh 安装器，生成 .env 与 Compose overlay，支持 --resume/--reconfigure
- 多架构 Docker 镜像（amd64/arm64），支持 Raspberry Pi

## 适用场景

- 在自家服务器上运行不依赖订阅的私人 AI 助手
- 会面前汇总项目资料、邮件与既往纪要并标出冲突
- 管理个人邮件、日历、任务、联系人与智能家居工具
- 保存长期记忆与个人日志并导出备份

## 场景标签

`AI 助手` `Agent 记忆` `RAG` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: This free, open-source, self-hosted AI assistant brings your emails, meeting notes and open commitments into view, 
> L177: - Four memories, strongest first: the rules and directives you give, always pinned and read whole at every turn; l

## 星数曲线

```mermaid
xychart-beta
    title "jgouviergmail/LIA-Assistant 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-12-03", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 79 --> 88
    line [80, 83, 82, 83, 84, 85, 87, 87]
```

2026-11-21 80 → 2026-12-20 87（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cfee704daf4d` · [字段定义](../../DATASET.md)*
