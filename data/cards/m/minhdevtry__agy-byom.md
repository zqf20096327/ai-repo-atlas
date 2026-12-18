# minhdevtry/agy-byom

⭐ 190 · Go · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/minhdevtry/agy-byom) · [官网](https://www.npmjs.com/package/agy-byom) · 个人维护 · 中文 README

**为 Google Antigravity 接入自有模型与订阅的本地网关插件**

以官方 sidecar 插件方式运行的本地网关，将用户的 API key 或订阅接入 Antigravity App/IDE/CLI 的模型选择器：支持 ChatGPT 订阅多账号池、Kiro、Anthropic 及任意 OpenAI/Anthropic 兼容端点（托管或本地）。不修改 Antigravity 应用文件，全部监听 127.0.0.1:24180，安装经 SHA-256 校验，可随应用更新存活。另可将自有模型接入 Orchestrator 与 /swarm（默认关闭），并提供 verify/fix/doctor 等诊断命令。前置条件是已安装并登录 Google Antigravity。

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

- 本地网关接入 OpenAI/Anthropic 兼容 API 与 ChatGPT 订阅多账号池
- 不 patch 应用文件，通过 shell hook + 官方 sidecar 插件集成，随更新存活
- 一条命令安装（npx/curl/PowerShell），SHA-256 校验，支持 verify/fix/doctor 诊断
- 可将自有模型接入 Orchestrator 与 /swarm，默认关闭

## 适用场景

- 在 Antigravity 模型选择器中使用自己的 API key 或本地运行时模型
- 让 ChatGPT 订阅账号在 Antigravity 中可用并查看各账号配额
- 免费账户层级下用自有模型运行 Orchestrator 与 /swarm 工作流

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Bring your own model to Google Antigravity.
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ac0847cb41c3` · [字段定义](../../DATASET.md)*
