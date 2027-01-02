# nambean/Pygg

⭐ 13 · Rust · MIT · 推送 2026-12-01 · [GitHub](https://github.com/nambean/Pygg) · [官网](http://inviv.vn) · 个人维护

**本地网关：编码代理触达用量上限时自动切换已接入模型**

Pygg 是运行在本机的 LLM 网关，监听 127.0.0.1:8741，面向 Claude Code、Codex、OpenCode 等编码代理与任何 OpenAI/Anthropic 格式工具。核心机制：请求以 `auto` 路由到用户自行接入的模型（API key、订阅套餐或本地 Ollama），遇 429/配额耗尽/超载时在代理看到错误前切换到路由中下一个可用模型并保留完整会话；每次尝试写入带成本来源（actual/estimated/unknown）的账本，支持按 key 的月度/日限额。另有 Smart Tasks（实验性）：经 MCP 把子任务委派给更便宜的代理，在 Git worktree 中运行并通过检查后才标记就绪。状态为 developer preview，未签名、无外部用户验证记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 限流/配额耗尽时整会话回退到路由中的下一个模型
- 每次尝试记录成本及其来源（actual/estimated/unknown）
- 经 MCP 的子任务委派：Git worktree 中运行，检查未通过标记 not ready
- 网关仅监听 127.0.0.1，provider 密钥存于 OS 凭据存储

## 适用场景

- 编码套餐达到用量上限时让代理无缝继续
- 把明确定义的子任务交给更便宜的模型并先过检查
- 追踪多个 provider 上每次请求的实际与估算花费
- 按月/按日为 API key 设置不可绕过的支出上限

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Pygg is a local gateway for Claude Code, Codex, OpenCode and any OpenAI- or Anthropic-format tool. When one provide
> L19: **Every day, the gateway.** Pygg runs on your computer. Connect the providers you already have (API keys, coding pl

## 星数曲线

```mermaid
xychart-beta
    title "nambean/Pygg 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-03 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3df9735e1f8a` · [字段定义](../../DATASET.md)*
