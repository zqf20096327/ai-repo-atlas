# HybridAIOne/hybridclaw

⭐ 166 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/HybridAIOne/hybridclaw) · [官网](https://www.hybridclaw.io/) · 组织维护

**自托管企业 AI 助手运行时：沙箱执行、凭据隔离、审批与记忆**

HybridClaw 是一个自托管的 AI 助手运行时，内置 79 个覆盖 CRM、营销、分析、财务、办公等业务的技能包，技能以确定性辅助函数实现并带评测场景与审批分级，宣称以 Qwen3.6-27B-FP8 为小模型验证基线。核心机制包括：凭据存于加密存储并通过 SecretRef 在执行时解析，使模型上下文不含原始密钥；LLM 输出视为不可信，敏感操作走审批策略；支持多智能体间端到端加密 A2A 通信。通过 Node.js 网关一个服务提供 web chat、TUI、管理控制台、Apps 画廊与 OpenAI 兼容 API，可接 Discord/Slack/Teams/Telegram/邮件等渠道。要求 Node.js >=22.23.4 <23，沙箱推荐 Docker。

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

- 凭据加密存储、SecretRef 执行时解析，模型上下文不含原始密钥
- 审批策略、沙箱边界、输出防护栏与哈希链审计
- 本地/代理/对等实例间端到端加密 A2A 多智能体通信
- Apple silicon 上托管的 MLX 本地模型安装与选择

## 适用场景

- 让小型模型通过结构化技能操作 Salesforce、GA4、Microsoft 365 等业务工具
- 在企业内部署带审批与审计的自托管助手
- 跨实例编排多个角色化智能体协作
- 在 Mac 上运行本地 MLX 模型驱动助手

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: HybridClaw - Enterprise-ready self-hosted AI assistant runtime
> L68: |Assistants that can act, not just chat|A gateway, web chat, Apps gallery, TUI, admin console, scheduler, tools, an
> L133: |Runtime|Gateway service, TUI client, web chat with Ideas, Outputs and notifications, Apps gallery, searchable adm

## 星数曲线

```mermaid
xychart-beta
    title "HybridAIOne/hybridclaw 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-22", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 158 --> 167
    line [159, 160, 161, 162, 163, 164, 165, 166, 166]
```

2026-11-02 159 → 2026-12-05 166（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c155f0307418` · [字段定义](../../DATASET.md)*
