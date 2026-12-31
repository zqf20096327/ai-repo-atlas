# minhdevtry/agy-byom

⭐ 465 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/minhdevtry/agy-byom) · [官网](https://minhdevtry.github.io/agy-byom/) · 个人维护

**为 Google Antigravity 接入自选模型与 API 密钥的本地网关插件**

独立的开源 Antigravity 插件，由运行在 127.0.0.1:24180 的本地网关支撑：将用户自己的 API 密钥、ChatGPT/Kiro 订阅账号或本地运行时接入 Antigravity App/IDE/CLI 的模型选择器、Orchestrator、Executor 与 /swarm。通过 shell hook 与官方 sidecar 插件修改端点设置，不改动 Google 二进制文件，因此签名与自动更新保持有效；可解锁免费档位的 Orchestrator 工作流（默认关闭）。提供 npx/curl 一键安装、SHA-256 校验、doctor/verify/fix 诊断命令与 BYOM Studio 网页配置界面。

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

- 本地网关在 127.0.0.1:24180 转发请求，不补丁 Antigravity 二进制
- 支持 Anthropic Messages、OpenAI Chat Completions/Responses 协议与多账号 ChatGPT 池
- 用自有模型解锁 Orchestrator 与 /swarm，不消耗 Google 模型配额
- 提供 presets 预设提供商、detect-local 本地运行时探测与 verify/fix/report 诊断链

## 适用场景

- 在 Antigravity 模型选择器里使用自己的 ChatGPT 订阅或 API 密钥
- 让 Antigravity 调用 Ollama/LM Studio 等本地运行时的模型
- 在免费档位账户上运行 Orchestrator 与 /swarm 工作流

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Use your ChatGPT subscription (Free, Plus, Pro), Kiro , Anthropic , any OpenAI- or Anthropic-compatible API , Ollam
> L71: **agy-byom is an independent Antigravity plugin backed by a local gateway for the App, IDE and CLI.** Connect local
> L84: |**Many providers, real protocols**|Anthropic Messages (prompt-cache breakpoints), OpenAI Chat Completions and Resp

## 星数曲线

```mermaid
xychart-beta
    title "minhdevtry/agy-byom 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 510
    line [12, 89, 120, 128, 137, 141, 145, 152, 154, 159, 165, 171, 175, 184, 190, 210, 220, 234, 253, 280, 328, 349, 369, 391, 434, 465]
```

2026-12-02 12 → 2026-12-31 465（+453）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `8d1f226e6e3e` · [字段定义](../../DATASET.md)*
