# di0rio/facet

⭐ 6 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/di0rio/facet) · [官网](https://facet.di0rio.dev) · 个人维护

**在一个桌面窗口统一运行 Claude/Codex 等多个 AI CLI 的客户端**

Rust（Tauri）编写的桌面客户端，在同一窗口与 Claude、Codex、Gemini、Grok、Cursor、OpenCode 六个 agent 对话。不调用模型 API，而是把各厂商官方 CLI 作为子进程运行，通过 ACP（Agent Client Protocol）或 claude 的 stream-json 通信，使用用户各自的付费套餐。提供 Chat/Code/Lean code 模式削减每轮发送的上下文，支持 4 个会话并排、SQLite 历史与套餐用量统计。安装各 agent 的 CLI 并登录后方可使用，Windows/Linux 提供自动更新，Linux 需 WebKitGTK 等依赖并从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以子进程方式运行各厂商官方 CLI，经 ACP 或 stream-json 通信
- Chat 模式不带 MCP 服务器、插件与项目文件以减少每轮 token
- 最多 4 个会话并排，历史存于 SQLite 并支持导出 Markdown
- 读取 CLI 本地报告的套餐用量（Claude/Codex 5h/7d 窗口）

## 适用场景

- 用一个窗口管理我订阅的多个 AI agent CLI
- 在代码项目中让 agent 以更少的 token 完成修改并审查 diff
- 查看各 agent 套餐的用量与剩余额度

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Facet never calls the model APIs. It runs each vendor's official CLI as a child process and talks to it over ACP (Ag
> L13: ## Agents

## 星数曲线

```mermaid
xychart-beta
    title "di0rio/facet 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-24"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-02 5 → 2026-12-24 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ee5ef1d195a7` · [字段定义](../../DATASET.md)*
