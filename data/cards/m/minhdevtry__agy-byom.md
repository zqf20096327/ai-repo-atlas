# minhdevtry/agy-byom

⭐ 349 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/minhdevtry/agy-byom) · [官网](https://minhdevtry.github.io/agy-byom/) · 个人维护

**为 Google Antigravity 接入自选模型与账号的本地网关插件**

独立开源插件，为 Google Antigravity（App/IDE/CLI）的模型选择器、Orchestrator、Executor 和 /swarm 接入用户自己的模型来源：ChatGPT 订阅（多账号池）、Kiro、Anthropic、OpenAI 兼容端点及 Ollama/LM Studio 本地运行时。由本地网关在 127.0.0.1:24180 改写端点设置与模型列表，通过 shell hook 和官方 sidecar 插件实现，不修改 Google 二进制文件，Antigravity 升级后仍可用。提供 npx/脚本一键安装、SHA-256 校验、doctor/verify/fix 诊断链。解锁 Orchestrator 功能默认关闭。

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

- 本地网关改写端点与模型列表，无需 patch Antigravity 二进制
- 支持 ChatGPT 订阅多账号池、Kiro、Anthropic Messages（prompt-cache breakpoints）与 OpenAI 协议
- 用自选模型在免费层解锁 Orchestrator 与 /swarm（默认关闭）
- verify/fix/doctor 提供全链路诊断，PASS/WARNING/FAIL/SKIPPED/UNKNOWN 单一判定

## 适用场景

- 在 Antigravity 中使用自己的 API key 或订阅账号而非 Google 配额
- 让 Antigravity 调用 Ollama/LM Studio 的本地模型
- 免费账号层启用 Orchestrator 与 /swarm 工作流

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L59: **agy-byom is an independent Antigravity plugin backed by a local gateway for the App, IDE and CLI.** Connect local
> L72: |**Many providers, real protocols**|Anthropic Messages (prompt-cache breakpoints), OpenAI Chat Completions and Resp

## 星数曲线

```mermaid
xychart-beta
    title "minhdevtry/agy-byom 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 382
    line [12, 89, 120, 128, 137, 141, 145, 152, 154, 159, 165, 171, 175, 184, 190, 210, 220, 234, 253, 280, 328, 349]
```

2026-12-02 12 → 2026-12-26 349（+337）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `778f5200aa72` · [字段定义](../../DATASET.md)*
