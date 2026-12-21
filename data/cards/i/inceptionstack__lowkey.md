# inceptionstack/lowkey

⭐ 76 · Shell · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/inceptionstack/lowkey) · 组织维护

**向 AWS 账户部署自托管 AI 编码 Agent 的安装器**

通过一行 curl 安装脚本，在用户 AWS 账户中以 CloudFormation 部署自托管的 AI Agent 全栈环境。以 pack 体系组织可部署的 Agent 运行时（OpenClaw、Claude Code、Hermes、NemoClaw、Kiro CLI、Codex CLI 等），配以三种 IAM 权限 profile（builder/account_assistant/personal_assistant）约束 Agent 的 AWS 访问范围；通过 bedrockify 提供 OpenAI 兼容的 Bedrock 代理。部署后提供 essential/optional bootstrap 脚本集，覆盖告警、编码规范、记忆搜索、浏览器自动化、Telegram 集成等配置。要求专用沙箱 AWS 账户与 AWS CLI 管理员权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行 curl 脚本交互式部署，支持 bash/zsh/AWS CloudShell
- 9 种 Agent pack 可选，含实验性标记与动态发现
- 三种 IAM 权限 profile 限制 Agent 对 AWS 资源的访问范围
- bedrockify 基础组件提供 OpenAI 兼容的 Bedrock 代理（端口 8090）

## 适用场景

- 在自己的 AWS 账户中部署 24/7 运行的个人 AI Agent
- 给编码 Agent 一个隔离的沙箱 AWS 账户来构建应用与管理基础设施
- 用只读权限的 Agent 做成本分析与架构评审
- 通过 Telegram/Discord/Slack 与自托管 Agent 交互

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L1: # LowKey Deployer: Self-Hosted AI Coding Agents on AWS — KiroCrew, OpenClaw, Claude Code, Codex, NemoClaw, Hermes
> L64: |`--pack <name>`|Agent pack: `openclaw`, `claude-code`, `hermes`, `nemoclaw`, `kiro-cli`, `codex-cli`, `pi`, `ironc
> L168: Lowkey uses a **pack-based architecture** for deploying different AI agent runtimes. Each pack is a self-contained

## 星数曲线

```mermaid
xychart-beta
    title "inceptionstack/lowkey 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-21"]
    y-axis "stars" 73 --> 77
    line [74, 75, 76, 75, 76, 76]
```

2026-11-22 74 → 2026-12-21 76（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `9985fdd8f9cd` · [字段定义](../../DATASET.md)*
