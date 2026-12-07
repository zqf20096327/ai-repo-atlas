# jgouviergmail/LIA-Assistant

⭐ 83 · Python · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/jgouviergmail/LIA-Assistant) · [官网](https://lia.jeyswork.com/) · 个人维护

**自托管个人/家庭 AI 助手：整合邮件与笔记，准备下一步行动**

自托管的多智能体对话助手，将邮件、会议记录与待办承诺汇入视图，帮助用户准备下一次沟通；核心机制包括 LangGraph 编排、Human-in-the-Loop 审批（如发送邮件前需确认草稿）、长期记忆注入、多语言界面（6 种）。提供引导式安装脚本生成 .env 与 Compose 配置，需 Linux 主机及 Git/Python/Docker Compose，支持 amd64/arm64 镜像可部署到 Raspberry Pi。Anthropic 与 DeepSeek key 为安装必填，Gemini key 可选用于记忆召回与文档检索。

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

- 60+ 功能模块，AGPL v3 许可，端到端自托管
- Human-in-the-Loop：邮件草稿等操作经用户审核后执行
- 长期记忆：对话后提取事实、可编辑/导出（CSV/JSON）
- 多智能体编排与企业级可观测性（Prometheus/Grafana）

## 适用场景

- 会面前汇总项目简报、近期邮件与上次会议纪要并标注冲突
- 家人/团队共享的自托管助手平台
- 管理个人邮件、日历、任务、联系人与智能家居工具

## 场景标签

`AI 助手` `聊天机器人` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4: This free, open-source, self-hosted AI assistant brings your emails, meeting notes and open commitments into view, t
> L49: **Have these ready:** a supported Linux host, Git, Python and Docker Compose; see the installer prerequisites for v
> L159: |Act, under your control|Orchestration, approvals, calls, creation and browser work|

## 星数曲线

```mermaid
xychart-beta
    title "jgouviergmail/LIA-Assistant 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-12-03", "2026-12-07"]
    y-axis "stars" 74 --> 84
    line [75, 79, 80, 83, 83]
```

2026-11-07 75 → 2026-12-07 83（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `13730269a7c5` · [字段定义](../../DATASET.md)*
