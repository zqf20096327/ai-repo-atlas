# gitseed-dev/gitseed

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/gitseed-dev/gitseed) · [官网](https://gitseed.dev) · 组织维护

**给开发者自托管的 AI 编码 agent 沙箱控制平面，隔离 Git 凭据**

自托管的开源控制平面：把 Claude Code、Codex、Gemini CLI、Antigravity、OpenCode 五个 agent CLI 运行在不含 Git 凭据的沙箱容器中，由独立的只读 broker 做 prepare→agent→finalize 三阶段扫描（密钥检测、blocked_paths），人工批准后开 PR 并附 Ed25519 签名的治理回执。提供 5 阶段 SDLC 流水线与 Fast-Track 模式、最多 3 模型并行评审、LiteLLM 网关的每运行 USD 上限、单用户 Personal Mode 订阅 OAuth、定时例程任务。Apache 2.0，零遥测，可 Docker/Kubernetes/完全气隙部署。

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

- agent 容器零 Git 凭据，只读 finalize 容器做密钥扫描与路径拦截后推送
- 每个 PR 附 Ed25519 签名回执，可离线验证
- 5 阶段 SDLC 流水线 + Fast-Track + 最多 3 agent 并行对比评审
- LiteLLM 网关统一云 API 与本地 Ollama/vLLM/LM Studio 后端，支持气隙部署

## 适用场景

- 让团队安全地跑 AI 编码 agent 而不暴露 Git 推送凭据
- 对 AI 生成的 PR 做强制审查门与可验证的审计回执
- 气隙/内网环境下用本地开源权重模型驱动编码 agent
- 给定时安全扫描、依赖审计等例程任务配置 agent 作业

## 场景标签

`模型网关` `代码审查` `编码 Agent` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L7: GitSeed is a self-hosted, open-source control plane for AI coding agents. It runs **Claude Code**, **Codex**, **Gemi
> L69: **Why not just run `claude`, `codex`, or `opencode` on your laptop?** Local CLIs are great for interactive work, bu
> L118: |**Team & Enterprise Cloud APIs (BYOK / LiteLLM)**|**Anthropic** (Claude), **OpenAI**, **Google Gemini**, **xAI (G

## 星数曲线

```mermaid
xychart-beta
    title "gitseed-dev/gitseed 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 17 --> 38
    line [18, 27, 28, 29, 31, 32, 33, 34, 37, 37]
```

2026-11-26 18 → 2026-12-08 37（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `61897f731f79` · [字段定义](../../DATASET.md)*
