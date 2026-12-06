# HybridAIOne/hybridclaw

⭐ 166 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/HybridAIOne/hybridclaw) · [官网](https://www.hybridclaw.io/) · 组织维护

**自托管企业 AI 助手运行时：沙箱执行+审批+密钥隔离**

HybridClaw 是一个自托管 AI 助手运行时，通过网关服务向 Web 聊天、TUI、Discord、Slack、Teams、Telegram、邮件、语音等界面提供同一套内存、策略与审计模型。内置 79 个业务技能（CRM、营销、分析、财务等），以确定性助手与评测场景实现，并针对 Qwen 小模型基线验证。安全机制包括加密密钥存储、SecretRef 执行时解析、审批策略、沙箱边界、哈希链审计；支持端到端加密 A2A 多代理通信、Apple silicon 上的 MLX 本地推理，以及迁移自 OpenClaw/Hermes 的预览导入。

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

- 79 个内置业务技能，带评测场景、凭据边界与审批分级
- 凭据隔离：密钥存于加密存储，模型上下文不含原始 API key
- 本地代理、HybridAI 托管代理与可信对等实例间的加密 A2A 通信
- Web 聊天描述即可生成 HTML 应用/仪表盘并存入 Apps 画廊

## 适用场景

- 自托管运行企业助手并接入 Slack/Discord/邮件等渠道
- 让小型本地模型通过结构化助手完成 CRM、发票等业务操作
- 多代理协同：按角色分配 coworker 并跨实例派发工作
- 在 Apple silicon Mac 上运行本地 MLX 模型驱动助手

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: HybridClaw - Enterprise-ready self-hosted AI assistant runtime
> L68: |Assistants that can act, not just chat|A gateway, web chat, Apps gallery, TUI, admin console, scheduler, tools, an

## 星数曲线

```mermaid
xychart-beta
    title "HybridAIOne/hybridclaw 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-22", "2026-11-29", "2026-12-03", "2026-12-06"]
    y-axis "stars" 158 --> 167
    line [159, 160, 161, 162, 163, 164, 165, 166, 166]
```

2026-11-06 159 → 2026-12-06 166（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cff566f3dbec` · [字段定义](../../DATASET.md)*
