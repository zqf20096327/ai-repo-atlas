# vanich-git/MelonTools

⭐ 13 · Swift · MIT · 推送 2026-12-28 · [GitHub](https://github.com/vanich-git/MelonTools) · 个人维护

**为 Codex 重度用户提供账户池、本地网关与定时任务的桌面应用**

面向每天使用 Codex 的开发者，将 Codex 账户存入本地保管库，展示实时配额，并在 127.0.0.1:18317 运行 OpenAI 与 Anthropic 兼容的本地网关，供 Codex 等工具调用所配置的账户。支持接入第三方模型服务商、跨账户池路由请求、自动重试容量错误，以及按 cron 计划运行提示词任务。提供 macOS（SwiftUI 原生）与 Windows（Tauri）两个客户端，全部数据留在本机，网关仅监听回环地址。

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

- Codex 账户池：本地保管库、配额刷新与跨池请求路由
- 本地 OpenAI/Anthropic 兼容网关（127.0.0.1:18317），带 API key、用量指标与审计日志
- 定时任务：按间隔或五字段 cron 运行提示词，含五种模板
- 内置 llama-server 运行 GGUF 模型，经 127.0.0.1:18318 提供 OpenAI 兼容端点

## 适用场景

- 管理多个 Codex 账户并在配额耗尽时自动切换
- 让本地或第三方工具通过统一的本地网关调用模型
- 按计划定时运行摘要、PR 审查、日志检查等提示词任务
- 在菜单栏/托盘随时查看 5 小时与每周配额余量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L25: Melon Tools is a desktop companion for people who work with Codex every day. It keeps your Codex accounts in a loca
> L37: |**Local OpenAI- and Anthropic-compatible gateway**|A loopback gateway on `127.0.0.1:18317` with OpenAI Chat Comple

## 星数曲线

```mermaid
xychart-beta
    title "vanich-git/MelonTools 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-30"]
    y-axis "stars" 7 --> 14
    line [8, 9, 10, 11, 12, 13, 13]
```

2026-12-01 8 → 2026-12-30 13（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9c0015109346` · [字段定义](../../DATASET.md)*
