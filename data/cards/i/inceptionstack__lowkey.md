# inceptionstack/lowkey

⭐ 77 · Shell · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/inceptionstack/lowkey) · 组织维护

**在自有 AWS 账户部署自托管 AI 编码 Agent 全栈的一键安装器**

LowKey Deployer 通过交互式或非交互式安装脚本，将多种 AI 编码 Agent 运行时（OpenClaw、Claude Code、Hermes、Kiro CLI、Codex CLI、KiroCrew 等 pack）以 CloudFormation 方式部署到用户的 AWS 专用沙箱账户。通过 pack/permission profile 两级配置控制代理权限（builder/account_assistant/personal_assistant），提供 Telegram 集成、引导脚本（bootstraps）、安装遥测（可关闭）与卸载脚本。要求 AWS CLI 与管理员权限，并建议在干净的专用账户中部署。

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

- 一键脚本安装 8 种 agent pack（openclaw/claude-code/hermes/kiro-cli/codex-cli/roundhouse/troika/kirocrew）
- 3 种 IAM 权限 profile 控制代理可操作的 AWS 资源范围
- bedrockify 基础 pack 提供 OpenAI 兼容的 Amazon Bedrock 代理
- 支持从 AWS CloudShell 直接运行安装，无需本地配置

## 适用场景

- 给自己开一个带 Agent 的 AWS 沙箱账户来构建应用和管理基础设施
- 部署只读的分析代理做成本分析与架构审查
- 通过 Telegram 与自托管的编码 Agent 交互

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # LowKey Deployer: Self-Hosted AI Coding Agents on AWS — KiroCrew, OpenClaw, Claude Code, Codex, Hermes
> L51: Run `curl -sfL install.lowkey.run | bash` — the installer walks you through **pack**, **profile**, **instance size*
> L171: Lowkey uses a **pack-based architecture** for deploying different AI agent runtimes. Each pack is a self-contained

## 星数曲线

```mermaid
xychart-beta
    title "inceptionstack/lowkey 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-28", "2027-01-01"]
    y-axis "stars" 74 --> 78
    line [75, 76, 75, 76, 77, 77]
```

2026-12-02 75 → 2027-01-01 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `4c5b3a560090` · [字段定义](../../DATASET.md)*
