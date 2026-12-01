# erayendes/app-store-connect-mcp

⭐ 75 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/erayendes/app-store-connect-mcp) · [官网](https://npmjs.com/package/@erayendes/asc-mcp) · 个人维护

**让 AI 通过 MCP 直接操作 App Store Connect/TestFlight 的本地服务器**

Heimdall 是一个基于 Apple 官方 OpenAPI 规范生成的 MCP 服务器，覆盖 App Store Connect API 与 App Store Server API（StoreKit 2），提供 14 个 profile、790 个工具。每个 profile 作为独立的小 MCP 服务器运行，可按需增删，提供 starter packs 按角色推荐组合。写入类操作前要求确认，支持只读模式；密钥存于 macOS Keychain，本地运行经 stdio 通信。个人业余开发，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Apple OpenAPI 规范生成 738 个工具并手写 52 个，共 790 个
- 14 个 profile/51 个子 profile 按需加载与增删
- 写入前确认机制（CONFIRM 输入、专用确认窗口）与审计日志（audit 命令）
- 密钥经 macOS Keychain 保存，本地 stdio 通信不经中间层

## 适用场景

- 让 AI 汇总差评并起草回复、排查卡在审核的构建
- 一句话在全球各国家/地区调整订阅定价
- 通过 AI 完成 TestFlight 分组添加构建等操作

## 场景标签

 · 领域:开发者工具/App Store 运营

## 证据(README 行号)

> L29: One package for the **App Store Connect API** and the **App Store Server API (StoreKit 2)**, built from Apple's own
> L43: ### Runs on your machine
> L80: npx -y @erayendes/asc-mcp setup

## 星数曲线

```mermaid
xychart-beta
    title "erayendes/app-store-connect-mcp 星数(近 14 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-01"]
    y-axis "stars" 51 --> 77
    line [53, 54, 53, 56, 57, 58, 61, 62, 66, 72, 73, 74, 75, 75]
```

2026-10-29 53 → 2026-12-01 75（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b0f9e0a2ee68` · [字段定义](../../DATASET.md)*
