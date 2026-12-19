# HybridAIOne/hybridclaw

⭐ 166 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/HybridAIOne/hybridclaw) · [官网](https://www.hybridclaw.io/) · 组织维护

**自托管企业 AI 助手运行时：沙箱执行、凭据隔离与审批控制**

HybridClaw 是一个可自托管的 AI 助手运行时，以 npm 包、macOS DMG 安装包和一键脚本形式分发，内置网关、Web 聊天、TUI、管理控制台与 OpenAI 兼容 API。内置 CRM、营销、分析、财务等业务技能助手，凭据保存在加密存储中、执行时经 SecretRef 解析，敏感操作走审批策略并记录审计事件。支持本地代理、托管代理与对等实例间的加密 A2A 通信，业务技能以 Qwen3.6-27B-FP8 为小模型基线验证。要求 Node.js ≥22.23.4，默认沙箱建议 Docker。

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

- 加密运行时凭据存储与 SecretRef 执行时解析，密钥不进入模型上下文
- 多渠道接入：Discord、Slack、Teams、Telegram、邮件、语音、Web 等
- Apple silicon 上托管 MLX 本地模型，含内存感知模型检查
- 本地/托管/对等实例间的端到端加密 A2A 信封通信与审批路由

## 适用场景

- 自托管企业助手处理 CRM、财务、办公文档等业务流程
- 在 Mac 上用本地模型运行助手并保持凭据不出上下文
- 多渠道（Slack/Teams/Telegram）接入同一套助手运行时
- 多智能体实例间加密协作并保留审计轨迹

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: HybridClaw - Enterprise-ready self-hosted AI assistant runtime
> L68: |Assistants that can act, not just chat|A gateway, web chat, Apps gallery, TUI, admin console, scheduler, tools, an

## 星数曲线

```mermaid
xychart-beta
    title "HybridAIOne/hybridclaw 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-29", "2026-12-03", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 162 --> 167
    line [163, 164, 165, 166, 165, 166, 166]
```

2026-11-20 163 → 2026-12-19 166（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `36599044de98` · [字段定义](../../DATASET.md)*
