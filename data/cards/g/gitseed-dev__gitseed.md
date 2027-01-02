# gitseed-dev/gitseed

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/gitseed-dev/gitseed) · [官网](https://gitseed.dev) · 组织维护

**AI 编码代理的自托管管控平台：代理写码但不接触 Git 密钥**

GitSeed 是面向 AI 编码代理的自托管控制平面：在无 Git 凭据的沙箱容器中运行 Claude Code、Codex、OpenCode、Gemini CLI、Antigravity、Grok Build 等编码代理，经三阶段 prepare→agent→finalize 流程，由只读 broker 做密钥扫描与 blocked_paths 检查后在人工批准后开 PR，每个 PR 附 Ed25519 签名的治理回执。提供 5 阶段 SDLC 工作流（Streamlined/Full/Fast-Track）、命名策略、按门审批角色、LiteLLM 硬性支出上限与 79 工具 MCP 服务器。依赖 Docker Compose 部署，要求约 4 GB 内存与 6 GB 磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段容器隔离：代理容器零 Git 凭据，finalize 只读容器执行密钥扫描与推送
- Ed25519 签名 PR 治理回执，可离线验证
- 支持 6 种 CLI 运行时及 Cloud BYOK、Amazon Bedrock、Ollama/vLLM/LM Studio 本地模型
- 命名策略、按门审批角色与硬性 LiteLLM USD 支出上限

## 适用场景

- 团队自托管管控 AI 编码代理，避免代理接触 Git/云凭据
- 对 AI 生成的 PR 做密钥扫描与人工门审批
- 限制 AI 编码支出的按运行 USD 上限管控

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: GitSeed is a self-hosted, open-source control plane for AI coding agents. It runs **Claude Code**, **Codex**, **Open
> L9: Apache 2.0 · zero telemetry · Cloud APIs, Amazon Bedrock, Personal Mode, or air-gapped with Ollama/vLLM
> L52: **Why not just run `claude`, `codex`, or `opencode` on your laptop?** Local CLIs are great for interactive work, bu

## 星数曲线

```mermaid
xychart-beta
    title "gitseed-dev/gitseed 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 32 --> 51
    line [33, 34, 37, 38, 40, 41, 42, 44, 45, 47, 48, 49, 50, 50]
```

2026-12-04 33 → 2027-01-02 50（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `6dd8d62ee405` · [字段定义](../../DATASET.md)*
