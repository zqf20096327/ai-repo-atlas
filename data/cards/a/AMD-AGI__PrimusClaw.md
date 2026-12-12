# AMD-AGI/PrimusClaw

⭐ 10 · TypeScript · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/AMD-AGI/PrimusClaw) · 组织维护

**在自控基础设施上编排 LLM agent 会话的平台**

PrimusClaw 包含三部分：Claw 编排平台（API/Brain/Hands 三角色单镜像运行，agent 会话在 per-session 沙箱 pod 中执行）、基于 Claw 的个人聊天助手（以 Microsoft Teams 为首个通道）、以及把开发者本机的 Claude Code/Codex/Cursor 会话接入 Claw 的连接器 CLI。状态依赖 PostgreSQL、NATS JetStream 与 S3 兼容存储，通过 SaFE 或身份服务签入，提供一键部署整个栈的脚本。所有包均为 0.x，接口与配置在次版本间可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Claw 以 API/Brain/Hands 三角色单容器镜像运行，会话在 per-session 沙箱内执行
- 连接器仅用出站 HTTPS，不开端口；代码与模型凭据留在开发者本机
- Stack 安装器一条命令安装 Agent Sandbox、Claw 与可选 LiteLLM 网关
- npm 发布带 Trusted Publishing（OIDC）与构建来源证明

## 适用场景

- 在自有 Kubernetes 集群上运行自主编码 agent 会话
- 通过 Teams 给团队成员提供接入 Claw 的个人助手
- 把本机的 Claude Code/Codex/Cursor 会话远程接入编排平台

## 场景标签

`编码 Agent` `AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: PrimusClaw is an open platform for running LLM agents on infrastructure you
> L16: agent orchestration platform: an API / Brain / Hands service triad that runs
> L17: autonomous agent sessions inside per-session sandboxes. The **personal agent**

## 星数曲线

```mermaid
xychart-beta
    title "AMD-AGI/PrimusClaw 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `7bd1532b61d9` · [字段定义](../../DATASET.md)*
