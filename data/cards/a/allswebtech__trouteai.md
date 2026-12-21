# allswebtech/trouteai

⭐ 28 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/allswebtech/trouteai) · [官网](https://www.allsweb.com/trouteai) · 组织维护

**自托管 AI 网关：一个 API 统一接入 290+ 提供商并自动回退**

以 npm 全局包分发的自托管 LLM 网关与路由器（MIT 许可）：在 Web 仪表板中添加提供商账户、创建 API 密钥，应用只需指向一个 base URL。同时提供 OpenAI 格式与 Anthropic 格式端点，内置 290+ 提供商接入；combo 机制将多个模型串成一条路由，出错或用量达限时按 17+ 种策略回退。依赖 Node.js 22.22.2+ 与 SQLite，凭据静态加密，无遥测；内置 Free combo 聚合 10 个提供商的免费额度（约每月 5700 万 token，以各提供商页面计数为准）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个端口同时暴露 OpenAI 与 Anthropic 兼容端点（chat/completions、responses、messages 等）
- combo 路由：按顺序、轮询、加权、成本优先等策略在错误与用量限 reached 时回退
- 针对编码工具的适配：Claude Code 模型发现、effort/thinking 参数透传、上下文超限错误可恢复措辞
- 本地运行，凭据加密、无遥测，数据存于单一本地文件夹

## 适用场景

- 让 Claude Code / Codex CLI 通过一个自建网关调用多个模型账户
- 聚合多个提供商免费额度并自动在达限账户间切换
- 为多个应用分配独立 API 密钥并统一查看用量、日志与成本估算

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Free, self-hosted AI gateway: one OpenAI- and Anthropic-compatible API for Claude Code, Codex and your apps, with f
> L49: **Your AI. Your Models. Your Rules.** TRouteAI is a free, open-source (MIT), self-hosted AI
> L31: - **290+ providers** by API key or account sign-in, among them Kiro, Claude Code, OpenAI Codex,

## 星数曲线

```mermaid
xychart-beta
    title "allswebtech/trouteai 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-12", "2026-12-21"]
    y-axis "stars" 27 --> 37
    line [36, 29, 28, 28]
```

2026-11-26 36 → 2026-12-21 28（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `30ae329fc5f9` · [字段定义](../../DATASET.md)*
