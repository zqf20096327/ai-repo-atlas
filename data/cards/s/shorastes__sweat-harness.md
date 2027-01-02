# shorastes/sweat-harness

⭐ 3 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/shorastes/sweat-harness) · 个人维护

**本地优先的多 AI 编码 agent 编排器与故障转移代理**

纯 Rust + Tauri v2 的本地零服务器编排器，混合调度 CLI 订阅 worker（Claude Code、Codex、Gemini CLI 等）、Anthropic/OpenAI 兼容 API 路由与本地 LLM（Ollama、LM Studio、llama.cpp、vLLM）。提供 git-worktree 并行 Swarm、HTTP 429/402 自动故障转移与 git diff 交接、本地 /v1 Anthropic+OpenAI 代理、AES-256-GCM 密钥保管库、Shadow-Git 回滚与 USD 支出追踪。提供桌面安装包与 CLI，UI 支持 EN/PT-BR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合 worker：CLI 订阅、API 路由与本地 LLM 混合调度，CLI 保留原生登录不计费两次
- HTTP 429/402/529 自动故障转移，保留部分输出并附带 git diff 交接
- chat 驱动的 git-worktree 隔离 Swarm 与 Bat Colony UI
- 本地 /v1 Anthropic + OpenAI 代理与 AES-256-GCM 加密密钥保管库

## 适用场景

- 在同一工作区内混合使用 Claude Code、Codex 等订阅 CLI 与 API 路由
- 配额耗尽时自动沿故障转移链切换模型继续任务
- 把格式化、提交信息等机械任务路由到本地 Ollama 模型
- 在聊天中创建多个 git-worktree 隔离的子 agent 并行开发

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Sweat Harness** is a standalone, local-first, zero-server **Meta-Harness** engineered to orchestrate hybrid AI co
> L46: |**Sweat Harness (`shorastes/sweat-harness`)** *(this repo)*|**Standalone Meta-Harness & Multi-Agent Orchestrator**

## 星数曲线

```mermaid
xychart-beta
    title "shorastes/sweat-harness 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `69bca6771606` · [字段定义](../../DATASET.md)*
