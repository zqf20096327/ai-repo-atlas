# HybridAIOne/hybridclaw

⭐ 166 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/HybridAIOne/hybridclaw) · [官网](https://www.hybridclaw.io/) · 组织维护

**自托管企业 AI 助手运行时，提供沙箱执行与审批治理**

HybridClaw 是一个可自托管运行的 AI 助手运行时，围绕一个本地网关提供 web 聊天、TUI、管理控制台、Apps 画廊和 OpenAI 兼容 API 等多种交互面。内置 79 个面向 CRM、营销、财务、办公等业务的技能包，带评测场景与审批分级。安全机制包括加密凭据存储（SecretRef 使密钥不进入模型上下文）、沙箱边界、审批策略与哈希链审计。支持本地代理与对等实例间的加密 A2A 通信，可从 OpenClaw/Hermes 迁移导入。要求 Node.js >=22，Docker 用于默认沙箱。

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

- 79 个内置业务技能，经 Qwen/Qwen3.6-27B-FP8 基线验证
- SecretRef 凭据隔离：密钥不进入模型上下文
- 网关统一支持 Discord、Slack、Teams、Telegram、邮件、语音等多渠道
- 本地代理与可信对等实例间的端到端加密 A2A 通信

## 适用场景

- 在企业内网自托管多渠道 AI 助手并控制敏感操作审批
- 让小参数模型通过结构化技能完成 CRM、财务等业务流程
- 在 Mac 上通过 MLX 运行本地模型驱动的助手
- 将多个代理组成可互相通信的协作网络

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: HybridClaw - Enterprise-ready self-hosted AI assistant runtime
> L68: |Assistants that can act, not just chat|A gateway, web chat, Apps gallery, TUI, admin console, scheduler, tools, an

## 星数曲线

```mermaid
xychart-beta
    title "HybridAIOne/hybridclaw 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-22", "2026-11-29", "2026-12-03", "2026-12-08"]
    y-axis "stars" 158 --> 167
    line [159, 160, 161, 162, 163, 164, 165, 166, 166]
```

2026-11-08 159 → 2026-12-08 166（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `dcbae4373f28` · [字段定义](../../DATASET.md)*
