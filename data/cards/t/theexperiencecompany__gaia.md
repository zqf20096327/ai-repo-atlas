# theexperiencecompany/gaia

⭐ 350 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/theexperiencecompany/gaia) · [官网](https://heygaia.io) · 组织维护

**面向个人用户的日常自动化 AI 助理：管理邮件、日历与待办**

GAIA 是一个开源个人 AI 助理：接入 Gmail 后每日自动分类邮件、起草回复、将邮件转为待办，接入日历后在会议前提供简报与提醒；用户可通过 iMessage、WhatsApp、Telegram、Slack、Discord、Web、桌面及移动端与其交互。提供云端托管（heygaia.io，付费计划）与自托管两条路径，自托管需 Linux/Mac 约 8 GB 内存与一个 AI key，通过 install.sh 脚本安装并依赖 Docker。许可为 PolyForm Noncommercial，商用需企业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接 Gmail/Calendar 后自动启用收件箱分诊、会议简报等预置工作流
- 支持通过 MCP server 接入任意工具，含社区市场与 gaia bridge 本机工具桥接
- 三层 agent 架构：会话 agent 仅委派，长任务后台执行
- 自托管可自行配置 AI provider（OpenAI、OpenRouter、Gemini 或本地 Ollama）

## 适用场景

- 每天自动分类 Gmail 收件箱并起草回复
- 会议前自动生成背景研究简报
- 用自然语言创建定时或事件触发的工作流
- 在自己的服务器上自托管并使用本地模型

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: GAIA is a personal AI assistant that can automate your whole day. Connect Gmail and it triages your inbox every mor
> L35: - **Proactive** — connect a tool and jobs start running on their own, no setup
> L44: - **Skills** — built on the open Agent Skills spec; install more from GitHub

## 星数曲线

```mermaid
xychart-beta
    title "theexperiencecompany/gaia 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-17", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 336 --> 349
    line [337, 338, 337, 339, 341, 342, 346, 347, 348, 348]
```

2026-12-04 337 → 2027-01-02 348（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1f75724c165a` · [字段定义](../../DATASET.md)*
