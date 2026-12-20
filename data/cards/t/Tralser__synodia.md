# Tralser/synodia

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Tralser/synodia) · 个人维护

**把已有的 AI 订阅与本地模型协调为一个团队的桌面应用/CLI**

Synodia 是桌面应用加 CLI，协调用户已订阅的 AI 服务与本地模型：将每项工作分派给 Claude、Codex、Gemini 或本机模型，跨服务商共享项目记忆，并在发送前估算 token 开销。路由、配额跟踪与差异比较由纯 Python 标准库实现，不消耗 token。通过各服务商官方 CLI 客户端与用户自有登录使用，不需要 API key；付费使用默认关闭、需显式开启。要求 Python 3.15+ 与 Git，在 Windows 与 Linux 上测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Chat/Council/Audit/Plan/Agent 五种协作模式，多模型独立作答或互审
- 跨服务商共享项目记忆（brief、决策、笔记）
- 发送前显示各 provider 的固定 token 开销与上下文大小
- 无服务器、无遥测，历史保存在本地 SQLite，Agent 在隔离副本中改文件

## 适用场景

- 在同一项目中组合使用已付费订阅与本地模型
- 多个模型独立回答同一问题后再比较综合
- 控制付费配额消耗并预览每次调用的开销

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Synodia is a desktop app and CLI that coordinates the AI plans and local models you already have.** It sends
> L56: There are already good tools for orchestrating AI, and Synodia doesn't try to replace them. It focuses on a few
> L65: |**Coordination at zero tokens**|Routing, memory selection and diffs are plain code. Models are used only for the w

## 星数曲线

```mermaid
xychart-beta
    title "Tralser/synodia 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 3 --> 8
    line [4, 7]
```

2026-12-19 4 → 2026-12-20 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `52882c2087b8` · [字段定义](../../DATASET.md)*
