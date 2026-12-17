# jgouviergmail/LIA-Assistant

⭐ 85 · Python · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/jgouviergmail/LIA-Assistant) · [官网](https://lia.jeyswork.com) · 个人维护

**自托管个人 AI 助手平台：聚合邮件/会议/待办并准备下一步行动**

以 AGPL v3 发布的自托管多智能体会话助手，通过 LangGraph 编排，覆盖对话、语音、长期记忆、个人日志、关系管理、会议纪要、新闻天气等 60+ 功能模块，带 Human-in-the-Loop 审批（如邮件草稿先审后发）与可观测性（Grafana/Prometheus）。提供引导式安装器（install.sh，生成 .env 与 Compose overlay），要求 Linux 主机加 Git、Python、Docker Compose，支持 amd64/arm64 多架构镜像含 Raspberry Pi。安装时需 Anthropic 与 DeepSeek 密钥，Gemini 密钥为可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 编排的多智能体 + Human-in-the-Loop 审批机制
- 长期记忆自动抽取、钉选与相关性注入（ADR-313）
- 六语言 i18n 与 60+ 功能模块，FEATURE flag 按需开关
- 引导式安装器支持 --resume/--reconfigure 与原子回滚

## 适用场景

- 会面前汇总项目简报、邮件与会议记录并标注冲突
- 自建家庭/个人主权 AI 平台，数据留在自己服务器
- 邮件草稿等敏感操作的人工审批工作流

## 场景标签

`AI 助手` `多智能体` `Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L4: This free, open-source, self-hosted AI assistant brings your emails, meeting notes and open commitments into view, t
> L10: LIA brings these two worlds together and creates her own category: a personal, family and sovereign AI platform fro
> L49: **Have these ready:** a supported Linux host, Git, Python and Docker Compose; see the installer prerequisites for v

## 星数曲线

```mermaid
xychart-beta
    title "jgouviergmail/LIA-Assistant 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-12-03", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 79 --> 86
    line [80, 83, 82, 83, 84, 85]
```

2026-11-18 80 → 2026-12-17 85（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d0a14d94384b` · [字段定义](../../DATASET.md)*
