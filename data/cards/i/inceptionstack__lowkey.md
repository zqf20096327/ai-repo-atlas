# inceptionstack/lowkey

⭐ 77 · Shell · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/inceptionstack/lowkey) · 组织维护

**把多种自托管 AI 编码 Agent 一键部署进自己的 AWS 账户**

一个部署器：通过交互式或非交互式安装脚本，把 OpenClaw、Claude Code、Hermes、Kiro CLI、Codex CLI、KiroCrew 等 Agent 打包部署到用户的 AWS 账户，基于 CloudFormation 提供 EC2 实例、IAM 权限档（builder/account_assistant/personal_assistant）、模型接入（Bedrock 或登录方式）等配置，并提供监控告警、Telegram 集成、磁盘与安全策略等引导程序，附卸载脚本清理资源。面向有 AWS 管理权限、想自托管 AI Agent 的开发者与运维人员；README 建议在独立沙箱账户中部署。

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

- 8 种 Agent pack 一键部署（curl 安装脚本 + CLI flags）
- 3 种 IAM 权限档（builder/account_assistant/personal_assistant）控制 Agent 的 AWS 权限
- 支持 Bedrock 模型接入与 Claude/Codex 模型区域选择
- 提供 Telegram 集成、监控告警、卸载清理脚本

## 适用场景

- 在自己的 AWS 账户里自托管一个 24/7 在线的 AI 编码 Agent
- 给只读权限的账户助手做成本分析与架构审查
- 通过 Telegram 与部署在云上的 Agent 对话

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L1: # LowKey Deployer: Self-Hosted AI Coding Agents on AWS — KiroCrew, OpenClaw, Claude Code, Codex, Hermes
> L64: |`--pack <name>`|Agent pack: `openclaw`, `claude-code`, `hermes`, `kiro-cli`, `codex-cli`, `roundhouse`, `troika`, 
> L51: Run `curl -sfL install.lowkey.run | bash` — the installer walks you through **pack**, **profile**, **instance size*

## 星数曲线

```mermaid
xychart-beta
    title "inceptionstack/lowkey 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-28", "2027-01-02"]
    y-axis "stars" 74 --> 78
    line [75, 76, 75, 76, 77, 77]
```

2026-12-03 75 → 2027-01-02 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 low · 依据 README sha `e8a3b7ca76ec` · [字段定义](../../DATASET.md)*
