# apoapostolov/hermes-agent-awesome-plugins

⭐ 59 · JavaScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/apoapostolov/hermes-agent-awesome-plugins) · 个人维护

**为 Hermes Agent 提供配额、会话、记忆等 26 个插件包**

面向 Hermes Desktop 与 CLI 工作流的插件包，共 26 个插件（25 个有公开版），覆盖统一供应商配额显示与轮换、卡死工具中断、推理与迭代预算、会话外观、置顶滚动、记忆写入审批（Approve/Reject）、RSS 阅读器及 Windows 无头桌面操控等。插件分 personal（可触达 Desktop 内部、SDK 契约外）与 public（遵循 Hermes plugin SDK）两棵树，通过 hermes plugins install 安装，pack 以 hermes-pack.yaml 固定 SHA 版本，MIT 许可，Python 与 JavaScript 实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Provider Status 读取 17 个供应商配额，支持多账号、低配额轮换与峰谷计量
- Memory Review 以复选框暂存记忆写入并人工批准/拒绝
- 插件分 personal/public 两树，public 遵循 Hermes plugin SDK 契约
- pack 版本以 hermes-pack.yaml 固定（SHA-pinned，20 个插件）

## 适用场景

- 统一监控 DeepSeek、GLM、Kimi 等多家供应商的配额与用量
- 在长会话中中断卡住的工具调用并管理迭代预算
- 审批 agent 对记忆库的写入操作
- 让 agent 无头操控 Windows 应用

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Plugins for Hermes Desktop: provider limits, long sessions, feeds, memory, the Windows desktop itself, and the agen
> L79: |Provider Status · public|Status-bar quota used/remaining. DeepSeek and GLM peak/off-peak gauges with countdowns. M

## 星数曲线

```mermaid
xychart-beta
    title "apoapostolov/hermes-agent-awesome-plugins 星数(近 16 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 34 --> 61
    line [37, 38, 39, 40, 42, 36, 50, 51, 52, 53, 54, 56, 57, 58, 59, 59]
```

2026-10-27 37 → 2026-11-29 59（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dd7d31c51766` · [字段定义](../../DATASET.md)*
