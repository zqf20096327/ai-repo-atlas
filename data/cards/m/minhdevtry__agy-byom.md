# minhdevtry/agy-byom

⭐ 391 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/minhdevtry/agy-byom) · [官网](https://minhdevtry.github.io/agy-byom/) · 个人维护

**让用户在 Google Antigravity 中接入自有 API key 与本地模型的插件+本地网关**

以本地网关（默认监听 127.0.0.1:24180）为后端的独立 Google Antigravity 插件，覆盖 App、IDE 与 CLI 三个界面。用户可将自己的 ChatGPT 订阅、Kiro、Anthropic、OpenAI 兼容 API 或 Ollama/LM Studio 等本地运行时接入 Antigravity 的模型选择器、Orchestrator、Executor 与 /swarm。通过 shell hook 与官方 sidecar 插件实现，不修改 Google 二进制文件，声称可在 Antigravity 更新后继续工作。提供 verify/fix/report 诊断命令、BYOM Studio 图形配置页与多账户 ChatGPT 池。需要已安装并登录的 Antigravity 与至少一个模型来源，端口 24180 须空闲。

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

- 本地网关转发请求，不修补 Google 二进制文件
- 支持 Anthropic Messages、OpenAI Chat Completions/Responses 协议与多账户 ChatGPT 池
- 可用自有模型解锁 Orchestrator 与 /swarm（默认关闭）
- verify/fix/report/doctor 诊断链与 SHA-256 校验更新

## 适用场景

- 在 Antigravity 模型选择器中使用自己的 API key 或订阅
- 通过 Ollama/LM Studio 让 Antigravity 调用本地模型
- 免费账户层级下运行 Orchestrator 与 /swarm 工作流

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Use your ChatGPT subscription (Free, Plus, Pro), Kiro , Anthropic , any OpenAI- or Anthropic-compatible API , Ollam
> L69: **agy-byom is an independent Antigravity plugin backed by a local gateway for the App, IDE and CLI.** Connect local
> L82: |**Many providers, real protocols**|Anthropic Messages (prompt-cache breakpoints), OpenAI Chat Completions and Resp

## 星数曲线

```mermaid
xychart-beta
    title "minhdevtry/agy-byom 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 428
    line [12, 89, 120, 128, 137, 141, 145, 152, 154, 159, 165, 171, 175, 184, 190, 210, 220, 234, 253, 280, 328, 349, 369, 391, 391]
```

2026-12-02 12 → 2026-12-29 391（+379）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bde387894520` · [字段定义](../../DATASET.md)*
