# irisworks/iris-core

⭐ 13 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/irisworks/iris-core) · [官网](https://irisflow.dev) · 个人维护

**自托管 Slack/Telegram AI 运维代理，可运行时自我扩展技能**

部署在自有 Linux 机器上的 AI 代理：通过 Slack、Telegram 或内置 Web UI 接收指令，执行命令、编写并热加载自身技能、按需派生子代理（可隔离在 Docker 或 Firecracker microVM 中）。技能以 SKILL.md 目录组织，热更新无需重启；渠道行为按 channels.json 配置（dm/admin/thread/leads/passthrough 等模式）；机密支持本地加密存储、注入代理或 Azure Key Vault；LLM 调用带重试、退避与上下文自动压缩；GitHub 作为技能与配置的持久化来源。安装为一条 curl 脚本，注册为 systemd 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时编写并热加载自身技能，无需重新部署
- 子代理按需派生，可选 Docker 或 Firecracker microVM（KVM 硬件隔离、jailer、seccomp）
- 三种传输通道：Slack、Telegram、可选内置 Web UI
- 五种 bash 沙箱隔离级别（host/bwrap/docker/firecracker 静态/动态池）

## 适用场景

- 在 Slack/Telegram 里让 AI 代理代为执行运维命令与搭建工作流
- 需要子代理运行在 microVM 隔离边界内的自托管部署
- 让代理把自写技能提交到私有 GitHub 仓库作为长期记忆
- 通过 passthrough 模式把消息转发到外部 HTTP 端点

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **An AI operator that never clocks out.** Message it on Slack, Telegram, or its
> L17: - **Self-extending** — Iris writes and hot-reloads her own skills; no redeploy to teach her something new
> L20: - **Provider-agnostic** — Anthropic, OpenAI, Azure AI Foundry, or AWS Bedrock, switchable via env vars

## 星数曲线

```mermaid
xychart-beta
    title "irisworks/iris-core 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `c0ea21eb289f` · [字段定义](../../DATASET.md)*
