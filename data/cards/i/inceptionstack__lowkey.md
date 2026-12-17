# inceptionstack/lowkey

⭐ 76 · Shell · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/inceptionstack/lowkey) · 组织维护

**一键向 AWS 账户部署自托管 AI 编码 Agent 的安装器**

通过 shell 安装器与 CloudFormation 模板，将多种 AI Agent 运行时（OpenClaw、Claude Code、Hermes、NemoClaw、Kiro CLI、Codex CLI 等 pack）部署到用户自己的 AWS 账户 EC2 实例上。提供三种权限 profile（builder/account_assistant/personal_assistant）控制 IAM 权限，附带 bedrockify 基础 pack 提供 OpenAI 兼容代理访问 Bedrock，并内置 CloudWatch 告警、内存搜索、Telegram 集成等引导脚本。要求专用沙箱 AWS 账户与 AWS CLI 管理权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 curl 命令交互式部署，支持 bash/zsh/AWS CloudShell
- 9+ 个 Agent pack 与 3 种 IAM 权限 profile 组合
- bedrockify 基础 pack 提供 OpenAI 兼容的 Amazon Bedrock 代理
- 内置 essential/optional/telegram 三组引导脚本与卸载命令

## 适用场景

- 在自己的 AWS 账户里搭建 24/7 在线运行的 AI 编码 Agent
- 以只读权限部署账户助手做成本分析与架构审查
- 通过 Telegram 与自托管 Agent 交互

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L51: Run `curl -sfL install.lowkey.run | bash` — the installer walks you through **pack**, **profile**, **instance size*
> L64: |`--pack <name>`|Agent pack: `openclaw`, `claude-code`, `hermes`, `nemoclaw`, `kiro-cli`, `codex-cli`, `pi`, `ironc
> L164: Lowkey uses a **pack-based architecture** for deploying different AI agent runtimes. Each pack is a self-contained

## 星数曲线

```mermaid
xychart-beta
    title "inceptionstack/lowkey 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 73 --> 77
    line [74, 75, 76, 75, 76, 76]
```

2026-11-18 74 → 2026-12-17 76（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `05cf2e094ed9` · [字段定义](../../DATASET.md)*
