# rynfar/meridian

⭐ 2,241 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rynfar/meridian) · [官网](https://www.npmjs.com/package/@rynfar/meridian) · 个人维护

**把 Claude/Antigravity 订阅接入 Pi、OpenCode 等编程客户端的本地 API 桥**

Meridian 是一个本地 API 桥接服务：让 Pi、OpenCode 等编程客户端使用用户的 Claude 订阅与 Antigravity 账户。Claude 请求经 Anthropic Agent SDK，Antigravity 经 Google 官方 agy CLI。提供浏览器用量面板与可选 macOS 应用管理服务、版本、插件与诊断，兼容 Anthropic Messages、OpenAI Chat Completions 等客户端 API。Node.js 22+ 运行，npm 全局安装，支持 Docker/Nix/Homebrew 部署；Antigravity 后端当前为预览状态，Linux/Windows 验证未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 API 桥接：用订阅账号将 Claude/Antigravity 接入编程客户端
- 兼容 Anthropic Messages、OpenAI Chat Completions 与 Responses 子集客户端 API
- 浏览器用量面板与可选 macOS 桌面应用（Apple Silicon DMG/ZIP）
- 支持 Docker、Nix、Homebrew 与 headless 部署，npm 包不装 Electron

## 适用场景

- 在 OpenCode/Pi 等客户端中直接使用 Claude 订阅额度
- 多账号配置与配额状态分开管理
- 本地查看请求历史、失败诊断与 prompt 缓存活动

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Meridian connects coding clients to **Claude and Antigravity using your subscription**.
> L14: Run Pi, OpenCode or another supported client against a local API, and manage
> L121: Meridian translates supported client requests at the provider boundary. It keeps

## 星数曲线

```mermaid
xychart-beta
    title "rynfar/meridian 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2213 --> 2244
    line [2215, 2219, 2220, 2221, 2222, 2224, 2223, 2224, 2227, 2230, 2232, 2234, 2233, 2235, 2238, 2239, 2240, 2241, 2242, 2241]
```

2026-11-25 2,215 → 2026-12-24 2,241（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `afa730169590` · [字段定义](../../DATASET.md)*
