# minhdevtry/agy-byom

⭐ 487 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/minhdevtry/agy-byom) · [官网](https://minhdevtry.github.io/agy-byom/) · 个人维护

**为 Google Antigravity 接入自有模型账号与本地运行时的插件**

以本地网关（默认 127.0.0.1:24180）为核心的独立 Antigravity 插件，覆盖 App、IDE 与 CLI：把 ChatGPT 订阅（多账号池）、Kiro、Anthropic、OpenAI 兼容端点及 Ollama/LM Studio 等本地运行时接入模型选择器、Orchestrator、Executor 与 /swarm。通过 shell hook 与官方 sidecar 插件实现，不修改 Google 二进制文件，可在 Antigravity 更新后继续工作。安装器校验 SHA-256，提供 verify/fix/report/doctor 诊断链；Orchestrator 解锁功能默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地网关转发请求，不 patch Antigravity 二进制，签名与自动更新保持有效
- 接入 ChatGPT 订阅、Kiro、Anthropic、OpenAI 兼容 API 与 Ollama/LM Studio 本地运行时
- 用自有模型解锁 Orchestrator 与 /swarm（默认关闭）
- verify/fix/report/doctor 完整诊断链与 SHA-256 校验安装

## 适用场景

- 用自己的 ChatGPT 订阅或 API key 在 Antigravity 中选模型
- 免费层级下让 Orchestrator 与 /swarm 跑在自己的模型上
- 在 Antigravity 中使用 Ollama/LM Studio 本地模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L73: **agy-byom is an independent Antigravity plugin backed by a local gateway for the App, IDE and CLI.** Connect local
> L86: |**Many providers, real protocols**|Anthropic Messages (prompt-cache breakpoints), OpenAI Chat Completions and Resp
> L6:  Use your ChatGPT subscription (Free, Plus, Pro), Kiro , Anthropic , any OpenAI- or Anthropic-compatible API , Ollam

## 星数曲线

```mermaid
xychart-beta
    title "minhdevtry/agy-byom 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 84 --> 523
    line [120, 128, 137, 141, 145, 152, 154, 159, 165, 171, 175, 184, 190, 210, 220, 234, 253, 280, 328, 349, 369, 391, 434, 465, 487, 487]
```

2026-12-04 120 → 2027-01-02 487（+367）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9a282984a393` · [字段定义](../../DATASET.md)*
