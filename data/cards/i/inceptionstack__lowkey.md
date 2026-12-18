# inceptionstack/lowkey

⭐ 76 · Shell · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/inceptionstack/lowkey) · 组织维护

**向 AWS 账户自托管部署全栈 AI 编码 Agent 的部署器**

提供一键安装脚本与 CloudFormation 模板，将多种 AI agent 运行时（OpenClaw、Claude Code、Hermes、NemoClaw、Kiro CLI、Codex CLI、Pi、IronClaw、Troika、Roundhouse）部署到用户自己的 AWS 账户中的 EC2 实例。安装器交互式选择 pack、权限 profile（builder/account_assistant/personal_assistant）与实例规格；通过 bedrockify 代理为多个 pack 提供 OpenAI 兼容的 Bedrock 模型接入；配套 essential/optional/telegram 三组 bootstrap 脚本配置监控、编码规范、记忆搜索、浏览器自动化、消息通道等。要求专用 sandbox AWS 账户与 AWS CLI 管理员权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键 curl 安装器，支持 bash/zsh/AWS CloudShell
- 多种 agent pack（OpenClaw/Claude Code/Codex CLI 等 10 个）按需部署
- 三级权限 profile 控制实例的 IAM 权限范围
- bedrockify systemd 代理将 Amazon Bedrock 暴露为 OpenAI 兼容接口

## 适用场景

- 在自己的 AWS 账户里部署 24/7 运行的个人 AI agent
- 为团队搭建带权限分级的 AWS 账户助手（成本分析、架构审查）
- 一键部署 Claude Code/Codex CLI 等编码 agent 的云上工作区
- 通过 Telegram/Discord/Slack 与自托管 agent 交互

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L1: # LowKey Deployer: Self-Hosted AI Coding Agents on AWS — KiroCrew, OpenClaw, Claude Code, Codex, NemoClaw, Hermes
> L64: |`--pack <name>`|Agent pack: `openclaw`, `claude-code`, `hermes`, `nemoclaw`, `kiro-cli`, `codex-cli`, `pi`, `ironc
> L164: Lowkey uses a **pack-based architecture** for deploying different AI agent runtimes. Each pack is a self-contained

## 星数曲线

```mermaid
xychart-beta
    title "inceptionstack/lowkey 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 73 --> 77
    line [74, 75, 76, 75, 76, 76]
```

2026-11-19 74 → 2026-12-18 76（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2f25f687d65e` · [字段定义](../../DATASET.md)*
