# rynfar/meridian

⭐ 2,224 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/rynfar/meridian) · [官网](https://www.npmjs.com/package/@rynfar/meridian) · 个人维护

**让编码客户端用订阅账号接入 Claude 与 Antigravity 的本地 API 网桥**

Meridian 是一个本地 API 桥接服务：将 Pi、OpenCode 等编码客户端连接到 Claude 与 Antigravity，使用用户自己的订阅账号。Claude 请求经 Anthropic Agent SDK 转发，Antigravity 请求经 Google 官方 agy CLI 处理；提供浏览器或可选 Mac 桌面应用管理 provider、请求历史与用量统计。支持 Anthropic Messages、OpenAI Chat Completions 等客户端 API。限制：不暴露部分原生参数，Linux/Windows 的认证验证未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 API 桥接编码客户端到 Claude（Agent SDK）与 Antigravity（官方 agy CLI）
- 用量面板：请求历史、配额状态、缓存活动
- 可选 macOS 桌面应用（Apple Silicon，签名 DMG/ZIP）
- 兼容 Anthropic Messages 与 OpenAI Chat Completions 客户端 API

## 适用场景

- 在 Pi/OpenCode 等客户端中用 Claude 订阅账号编写代码
- 通过浏览器面板查看各账号配额与请求用量
- 在无头服务器上以 Docker/Nix 运行桥接服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Meridian connects coding clients to **Claude and Antigravity using your subscription**.
> L121: Meridian translates supported client requests at the provider boundary. It keeps

## 星数曲线

```mermaid
xychart-beta
    title "rynfar/meridian 星数(近 22 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 2151 --> 2230
    line [2173, 2157, 2185, 2195, 2197, 2203, 2205, 2204, 2205, 2207, 2208, 2212, 2213, 2215, 2219, 2220, 2221, 2222, 2224, 2223, 2224, 2224]
```

2026-11-02 2,173 → 2026-12-05 2,224（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7742986e3198` · [字段定义](../../DATASET.md)*
