# HybridAIOne/hybridclaw

⭐ 166 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/HybridAIOne/hybridclaw) · [官网](https://www.hybridclaw.io/) · 组织维护

**自托管企业 AI 助手运行时：沙箱执行、凭据隔离与审批治理**

以 Node.js 网关服务为核心的自托管 AI 助手运行时，捆绑 CRM、营销、财务、办公等业务技能包，内置 eval 场景、审批分级与 SecretRef 凭据隔离（密钥不进入模型上下文）。多通道接入 Discord/Slack/Teams/Telegram/邮件/语音等，本地代理与可信对等实例间支持端到端加密 A2A 通信。提供 Web 聊天、TUI、管理控制台与 OpenAI 兼容 API，支持 Apple silicon 上 MLX 本地模型，可选用 HybridAI 云平台托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SecretRef 凭据隔离：密钥存于加密存储，模型上下文不含原始 API key
- 多代理 A2A 加密通信与审批感知的通道路由
- 捆绑带 eval 场景的业务技能，以 Qwen3.6-27B-FP8 作为小模型验证基线
- 一个运行时覆盖 web/TUI/Discord/Slack/Teams/邮件/语音/API 多种接入面

## 适用场景

- 企业自托管部署可审批、可审计的 AI 助手团队
- 让小模型在结构化护栏下操作 Salesforce/HubSpot/Microsoft 365 等业务工具
- 在 Mac 上本地运行模型驱动助手，凭据不出本机
- 跨实例组织多个角色化代理协作并交换加密消息

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: HybridClaw - Enterprise-ready self-hosted AI assistant runtime
> L68: |Assistants that can act, not just chat|A gateway, web chat, Apps gallery, TUI, admin console, scheduler, tools, an
> L133: |Runtime|Gateway service, TUI client, web chat with Ideas, Outputs and notifications, Apps gallery, searchable adm

## 星数曲线

```mermaid
xychart-beta
    title "HybridAIOne/hybridclaw 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-29", "2026-12-03", "2026-12-17", "2026-12-18"]
    y-axis "stars" 162 --> 167
    line [163, 164, 165, 166, 165, 166]
```

2026-11-19 163 → 2026-12-18 166（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ae3d871f6b67` · [字段定义](../../DATASET.md)*
