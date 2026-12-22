# minhdevtry/agy-byom

⭐ 234 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/minhdevtry/agy-byom) · [官网](https://minhdevtry.github.io/agy-byom/) · 个人维护

**把自有 API key/订阅接入 Google Antigravity 模型选择器的本地网关**

作为 Antigravity 官方 sidecar 插件运行，在本地 127.0.0.1:24180 启动一个网关，将用户的 API key 或订阅（ChatGPT Free/Plus/Pro、Kiro、Anthropic、OpenAI 兼容及本地运行时）接入 Antigravity App/IDE/CLI 的模型选择器、Orchestrator 与 /swarm，不修改应用文件、不触碰 Google 登录。提供 BYOM Studio 配置界面、verify/fix/doctor 诊断链、多账号 ChatGPT 配额显示；Orchestrator 解锁默认关闭。跨 Linux/macOS/Windows 分发，MIT 许可。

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

- 本地网关接入多种 API key/订阅/本地运行时，无需修改 Antigravity 应用文件
- SHA-256 校验的一条命令安装与自更新，保留用户配置
- verify/fix/report/doctor 组成的链路诊断与按账号 ChatGPT 配额展示
- 可用自有模型解锁 Orchestrator 与 /swarm（默认关闭）

## 适用场景

- 在 Antigravity 中使用自己的 OpenRouter/DeepSeek 等模型而非默认配额
- 将 ChatGPT 订阅接入 Antigravity 的模型选择器
- 用 Ollama/LM Studio 等本地运行时驱动 Antigravity 的 Orchestrator 工作流

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L57: **agy-byom is a plugin for Antigravity**, used the official way as a sidecar plugin. It runs a local gateway that b
> L71: |**Unlock Orchestrator and `/swarm`, even on free tiers**|Adds an Orchestrator backed by your own models, so Orches

## 星数曲线

```mermaid
xychart-beta
    title "minhdevtry/agy-byom 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 256
    line [12, 89, 120, 128, 137, 141, 145, 152, 154, 159, 165, 171, 175, 184, 190, 210, 220, 234]
```

2026-12-02 12 → 2026-12-22 234（+222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f192540bb80c` · [字段定义](../../DATASET.md)*
