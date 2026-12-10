# mindsdb/anton

⭐ 754 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/mindsdb/anton) · [官网](https://mindsdb.github.io/anton/) · 组织维护

**可接管任意任务的自进化 AI agent，终端独立运行或嵌入 Cowork**

MindsHub 维护的开源 agentic harness，作为 MindsHub Cowork 的默认 agent，也可通过安装脚本在终端独立运行。用户描述目标后由 agent 自行规划步骤：发邮件、整理收件箱、管日历、连数据库做报表、抓网页做研究，并能自己编写集成代码接入 WhatsApp/Telegram 等渠道。机制上以执行 scratchpad 为核心，带凭证保险库（不让 LLM 接触密钥）、隔离代码执行、多层记忆与持续学习；Web 搜索按所接 LLM provider 决定执行方式，通用 OpenAI 兼容端点需额外配置 Exa/Brave key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自描述核心为执行 scratchpad，动态承担 web/DB/文件等任务所需能力
- 凭证保险库隔离密钥与隔离代码执行环境
- 多层记忆（session/语义/长期）与持续学习，工作区含 episodes/rules/lessons 文件
- 连接 Gmail、postgres 等数据源并代为操作

## 适用场景

- 让 agent 代为清理上千封邮件并自动退订营销邮件
- 用自然语言生成多数据源的行情仪表盘与定时报表
- 让 agent 自己写集成代码，从手机上通过 WhatsApp 与其对话
- 工作流自动化：监控数据源变化并触发动作

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Anton is the open-source agentic harness that powers **MindsHub Cowork** — a self-improving AI agent you can hand a
> L16: Hand it real work: create and send reports, clear your inbox, manage your calendar and CRM, book flights, and more.

## 星数曲线

```mermaid
xychart-beta
    title "mindsdb/anton 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-20", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-10"]
    y-axis "stars" 752 --> 758
    line [757, 756, 755, 753, 754, 754]
```

2026-11-11 757 → 2026-12-10 754（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `2d327ed38a2c` · [字段定义](../../DATASET.md)*
