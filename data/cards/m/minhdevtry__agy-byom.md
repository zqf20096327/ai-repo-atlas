# minhdevtry/agy-byom

⭐ 184 · Go · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/minhdevtry/agy-byom) · [官网](https://www.npmjs.com/package/agy-byom) · 个人维护 · 中文 README

**把自有模型/订阅接入 Google Antigravity 的本地网关插件**

agy-byom 以官方 sidecar 插件方式为 Google Antigravity（App/IDE/CLI）提供本地网关，运行在 127.0.0.1:24180，将用户的 API key 或订阅（ChatGPT 多账号池、Kiro、Anthropic、OpenAI/Anthropic 兼容端点）以及本地运行时引入模型选择器、Orchestrator 与 /swarm。不修改 Antigravity 应用文件，不读取 Google OAuth token；提供 verify/fix/report 自检链路、BYOM Studio 配置界面，并可解锁免费档位的 Orchestrator（默认关闭）。支持 Linux/macOS/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地网关接入 OpenAI/Anthropic 兼容 API、ChatGPT 订阅多账号池与本地运行时
- 不 patch 应用文件、仅监听 127.0.0.1:24180，随 Antigravity 更新保持可用
- verify/doctor/fix/report 全链路自检与修复
- 可用自有模型解锁 Orchestrator 与 /swarm（默认关闭）

## 适用场景

- 在 Antigravity 模型选择器中使用自己的 API key 或 ChatGPT 订阅
- 让 Orchestrator//swarm 跑在自有模型上而不占 Google 配额
- 接入 Ollama 等本地模型到 Antigravity

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L57: **agy-byom is a plugin for Antigravity**, used the official way as a sidecar plugin. It runs a local gateway that b
> L71: |**Unlock Orchestrator and `/swarm`, even on free tiers**|Adds an Orchestrator backed by your own models, so Orches

## 星数曲线

```mermaid
xychart-beta
    title "minhdevtry/agy-byom 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 201
    line [12, 89, 120, 128, 137, 141, 145, 152, 154, 159, 165, 171, 175, 184]
```

2026-12-02 12 → 2026-12-18 184（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a4936740268e` · [字段定义](../../DATASET.md)*
