# HybridAIOne/hybridclaw

⭐ 166 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/HybridAIOne/hybridclaw) · [官网](https://www.hybridclaw.io/) · 组织维护

**面向企业的自托管 AI 助手运行时，带沙箱、审批与记忆**

自托管的多渠道 AI 助手运行时：一个本地网关同时支撑 Web 聊天、TUI、Discord、Slack、Teams、Telegram、邮件等接入面，内置 CRM、营销、财务、办公等业务技能包，技能以带测试与 eval 场景的确定性助手实现，并针对 Qwen 小模型基线验证。安全机制包括加密凭证存储（SecretRef，凭证不进入模型上下文）、审批策略、沙箱执行与哈希链审计。支持 Apple silicon 上 MLX 本地推理、多 Agent A2A 加密通信，Node.js >=22 运行。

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

- 凭证与模型上下文隔离：SecretRef 保证密钥不进入 prompt
- 内置经 eval 验证的业务技能包（CRM/营销/财务/办公）
- 本地 MLX 模型管理（Apple silicon，macOS 15+）与 OpenAI 兼容 API
- 多 Agent A2A 加密通信与审批分级、哈希链审计

## 适用场景

- 自托管一个可接入 Slack/Teams/邮件的企业助手
- 让小模型通过结构化技能完成 CRM、发票等业务操作
- 在 Mac 上本地运行模型驱动的助手而无需暴露 API 密钥
- 管理多个角色分工的 Agent 团队并保留审计记录

## 场景标签

`多智能体` `AI 助手` `编码 Agent` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L13: HybridClaw - Enterprise-ready self-hosted AI assistant runtime
> L68: |Assistants that can act, not just chat|A gateway, web chat, Apps gallery, TUI, admin console, scheduler, tools, an

## 星数曲线

```mermaid
xychart-beta
    title "HybridAIOne/hybridclaw 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-03", "2026-12-17", "2026-12-18", "2026-12-26"]
    y-axis "stars" 163 --> 167
    line [164, 165, 166, 165, 166, 166]
```

2026-11-27 164 → 2026-12-26 166（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e87172bdd1e8` · [字段定义](../../DATASET.md)*
