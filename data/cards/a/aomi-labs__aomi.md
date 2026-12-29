# aomi-labs/aomi

⭐ 16 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/aomi-labs/aomi) · [官网](https://aomi.dev/) · 组织维护

**给开发者提供 AI 链上操作的前端组件与 SDK**

Aomi 是一个区块链 agentic AI 工具集，提供 React 聊天组件、无头 React 运行时、TypeScript SDK 和终端 CLI，用于构建对话与钱包操作界面。组件支持浏览器钱包作为默认认证方式、可选 Privy 集成；CLI 与 SDK 共享会话、账户、guard 与 Pipeline 契约。仓库以 pnpm monorepo 组织，含部署应用（Portal、Build）、示例工程与共享包。许可为 MIT。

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

- 四个 npm 包：聊天 Widget、无头运行时、传输/账户 SDK、CLI
- 浏览器钱包默认认证，可选 Privy 集成
- CLI 支持会话列表、重命名归档、编辑重跑、账户对账等操作
- 提供 Vite、Next.js 与 headless 集成示例

## 适用场景

- 在自己 React 应用中嵌入链上 AI 助手聊天组件
- 通过终端 CLI 进行对话与钱包账户操作
- 构建自定义 UI 接入 aomi 对话运行时与链上 Pipeline

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Aomi provides a React chat widget, a headless React runtime, a TypeScript SDK
> L10: |`@aomi-labs/client`|Browser and Node transport, accounts and Pipeline SDK|
> L24:   return <AomiWidget agent="aomi/main" />;

## 星数曲线

```mermaid
xychart-beta
    title "aomi-labs/aomi 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-27", "2026-12-29"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-11-30 15 → 2026-12-29 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `3147b5b5909a` · [字段定义](../../DATASET.md)*
