# gitseed-dev/gitseed

⭐ 48 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/gitseed-dev/gitseed) · [官网](https://gitseed.dev) · 组织维护

**AI 编码 agent 的自托管控制平面：沙箱运行与密钥隔离**

GitSeed 是一个自托管的 AI 编码 agent 控制平面，将 Claude Code、Codex、Gemini CLI、Antigravity、OpenCode 等编码 agent 运行在无 Git 凭据的沙箱容器中；独立的只读 broker 容器扫描 diff 中的密钥与 blocked paths，经人工批准后打开 PR，每个 PR 附带 Ed25519 签名回执。支持 Anthropic/OpenAI/Gemini/xAI/Amazon Bedrock/Ollama/vLLM 作为模型后端，经 LiteLLM 设置硬性美元支出上限。以 Docker Compose 部署，提供 Web UI、CLI/TUI、Helm chart 与 MCP 服务器。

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

- 3 阶段容器隔离（prepare→agent→finalize），agent 持零 Git 凭据
- 每个 PR 附带可离线验证的 Ed25519 签名治理回执
- 5 阶段 SDLC 流水线与 Named Policies、每门审批角色
- 经 LiteLLM 对多种模型后端强制单次运行美元上限

## 适用场景

- 团队在沙箱中统一运行多种编码 agent 并审批其 PR
- 隔离 agent 与 SSH/云凭据以降低凭证泄露风险
- 对 agent 产生的代码变更留存可验证的审计回执
- 通过 cron 例程运行夜间安全巡检与依赖审计

## 场景标签

`代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: GitSeed is a self-hosted, open-source control plane for AI coding agents. It runs **Claude Code**, **Codex**, **Gemi
> L9: Apache 2.0 · zero telemetry · Cloud APIs, Amazon Bedrock, Personal Mode, or air-gapped with Ollama/vLLM
> L22: **Prerequisites:** Docker 24+ with Compose v2, ~4 GB RAM, and ~6 GB free disk space (pulls pre-built multi-arch ima

## 星数曲线

```mermaid
xychart-beta
    title "gitseed-dev/gitseed 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-24"]
    y-axis "stars" 15 --> 51
    line [18, 27, 28, 29, 31, 32, 33, 34, 37, 38, 40, 41, 42, 44, 45, 47, 48, 48]
```

2026-11-26 18 → 2026-12-24 48（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c675c40109ca` · [字段定义](../../DATASET.md)*
