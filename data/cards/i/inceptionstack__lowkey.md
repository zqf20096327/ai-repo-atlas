# inceptionstack/lowkey

⭐ 76 · Shell · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/inceptionstack/lowkey) · 组织维护

**在自己的 AWS 账户中一键部署自托管 AI 编码 Agent 的部署器**

Lowkey Deployer 通过一条 shell 安装命令，将多种 AI 编码 Agent（OpenClaw、Claude Code、Hermes、NemoClaw、Kiro CLI、Codex CLI 等）以 CloudFormation 栈形式部署到用户自己的 AWS 账户。提供三种 IAM 权限档位（builder/account_assistant/personal_assistant）、按 pack 组织的 Agent 运行时架构、bedrockify 模型代理，以及 CloudWatch 告警、密钥管理、Telegram 集成等引导配置。要求专用沙盒 AWS 账户与 AWS CLI 管理权限，部署于 Graviton 实例。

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

- 一条 curl 命令交互式安装，支持非交互 CLI 参数
- 三种 IAM 权限档位与多种 Agent pack 可选
- bedrockify 基础 pack 提供 OpenAI 兼容的 Bedrock 代理
- 多组引导脚本配置告警、安全、MCP 工具、内存搜索等

## 适用场景

- 在自己的 AWS 账户中运行 24/7 常驻的 AI 编码 Agent
- 给 Agent 配只读权限做账户成本分析与架构审查
- 为个人助理用途部署仅限 Bedrock 访问的隔离 Agent

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L1: # LowKey Deployer: Self-Hosted AI Coding Agents on AWS — KiroCrew, OpenClaw, Claude Code, Codex, NemoClaw, Hermes
> L64: |`--pack <name>`|Agent pack: `openclaw`, `claude-code`, `hermes`, `nemoclaw`, `kiro-cli`, `codex-cli`, `pi`, `ironc

## 星数曲线

```mermaid
xychart-beta
    title "inceptionstack/lowkey 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-20"]
    y-axis "stars" 73 --> 77
    line [74, 75, 76, 75, 76, 76]
```

2026-11-21 74 → 2026-12-20 76（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5cf0648fde35` · [字段定义](../../DATASET.md)*
