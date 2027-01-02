# getarcaneapp/mcp

⭐ 3 · Go · BSD-3-Clause · 推送 2027-01-01 · [GitHub](https://github.com/getarcaneapp/mcp) · [官网](http://getarcaneapp.github.io/mcp/) · 个人维护

**把 Arcane Docker 管理平台 API 暴露给 AI 助手的 MCP 服务器**

将 Arcane（Docker 管理平台）的 API 能力封装为 551 个动作、55 个域，通过三种 MCP 工具面（dynamic 默认 2 个工具、meta 55 个、individual 551 个）供 Claude、Cursor、VS Code、Codex 等 MCP 客户端调用，支持 stdio 与 HTTP 两种传输。破坏性操作需 confirm: true 确认，支持只读模式、安全模式与按名称排除；无遥测、不存储数据。提供单二进制及 npm/PyPI/NuGet/Homebrew 分发，独立于 Arcane 发版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 551 个动作覆盖 Arcane API 全部能力，CI 强制 1:1 对齐
- 三种工具面按上下文开销选择（约 900/41k/662k tokens）
- 破坏性操作需 confirm: true，支持只读/安全模式
- npm、PyPI、NuGet、Homebrew、GHCR 多渠道分发并附签名与 SBOM

## 适用场景

- 用自然语言让 AI 助手查询、部署、管理容器与 Compose 项目
- 通过共享 HTTP 服务器让多人各自凭钥管理 Docker 环境
- 给桌面 MCP 客户端一键接入 Arcane 管理的自托管服务

## 场景标签

 · 领域:开发运维/容器管理

## 证据(README 行号)

> L11: **All of Arcane for your AI assistant.** Every capability of the Docker management platform's API, as 551 actions i
> L23: - **Three tool surfaces.** `dynamic`, the default: 2 tools, ~900 tokens of context. `meta`: 55 tools, ~41 k tokens.

## 星数曲线

```mermaid
xychart-beta
    title "getarcaneapp/mcp 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `73792da89cc0` · [字段定义](../../DATASET.md)*
