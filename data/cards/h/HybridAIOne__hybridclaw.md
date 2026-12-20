# HybridAIOne/hybridclaw

⭐ 166 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/HybridAIOne/hybridclaw) · [官网](https://www.hybridclaw.io/) · 组织维护

**自托管企业 AI 助手运行时：沙箱执行、凭据隔离、审批与记忆**

以 Node.js 运行的自托管 AI 助手运行时，提供网关服务、Web 聊天、TUI、管理控制台与 OpenAI 兼容 API 等多种使用面。内置 CRM、营销、分析、财务等业务技能包，带评测场景、凭据边界与审批分级；凭据经加密存储并在执行时以 SecretRef 解析，不进入模型上下文。支持本地/代理/对等实例间的加密 A2A 通信、Apple silicon 上由 MLX 管理的本地模型，以及 Discord、Slack、Teams、Telegram、邮件、语音等渠道接入。要求 Node.js >=22，Docker 推荐用于默认沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SecretRef 凭据隔离：API key 等不进入模型上下文
- 加密 A2A 信封的多智能体通信与对等实例互信
- Apple silicon 上内存感知的 MLX 本地模型管理
- OpenAI 兼容 API 与 Docker/主机两种执行方式

## 适用场景

- 企业自托管助手并接入 Slack/Teams/邮件等渠道
- 让小模型通过结构化技能执行 CRM、财务、办公等业务操作
- 对敏感操作配置审批策略与沙箱边界
- 在 Mac 上本地运行模型并保持凭据不出上下文

## 场景标签

`AI 助手` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: HybridClaw - Enterprise-ready self-hosted AI assistant runtime
> L68: |Assistants that can act, not just chat|A gateway, web chat, Apps gallery, TUI, admin console, scheduler, tools, an
> L109: |Web Chat|`http://127.0.0.1:9090/chat`|Chat, ideas, outputs, notifications, model and agent switching|

## 星数曲线

```mermaid
xychart-beta
    title "HybridAIOne/hybridclaw 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-29", "2026-12-03", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 162 --> 167
    line [163, 164, 165, 166, 165, 166, 166]
```

2026-11-21 163 → 2026-12-20 166（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a3113d532927` · [字段定义](../../DATASET.md)*
