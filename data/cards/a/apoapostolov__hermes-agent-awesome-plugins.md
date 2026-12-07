# apoapostolov/hermes-agent-awesome-plugins

⭐ 65 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/apoapostolov/hermes-agent-awesome-plugins) · 个人维护

**为 Hermes Agent 桌面/CLI 用户提供的 27 插件扩展包**

面向 Hermes Agent 桌面与 CLI 用户的插件包，共 27 个插件（25 个有公开目录版）。功能覆盖：多提供商配额状态栏（DeepSeek/GLM 峰谷仪表、多账户轮换、Grok/Codex OAuth、免 API key 读取 Claude Pro/Max 配额）、迭代与推理预算控制、卡死工具中断、会话外观/置顶/滚动、记忆写入审批队列、RSS 阅读器、Windows 无障碍树操作等。分 personal（可触达应用内部，桌面更新可能破坏）与 public（限于插件 SDK）两棵树，21 个插件以 SHA 固定在 hermes-pack.yaml。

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

- 状态栏展示 17 家模型/工具提供商配额，支持多账户与低配额轮换
- personal 版经 Hermes 只读账户快照免 API key 显示 Claude Pro/Max 配额
- Memory Review 插件对记忆写入提供 Approve/Reject 审批队列
- personal/public 双树：SDK 内目录版与依赖应用内部的完整版

## 适用场景

- 集中监控多家 LLM 提供商的会话与周期配额用量
- 限制 Agent 每轮的迭代次数与推理开销
- 审批 Agent 对记忆库的写入内容
- 在 Hermes 桌面端内聚合阅读 RSS 订阅源

## 场景标签

 · 领域:AI Agent 工具/客户端插件

## 证据(README 行号)

> L7:  Plugins for Hermes Desktop: provider limits, long sessions, feeds, memory, the Windows desktop itself, and the agen
> L83: |Provider Status · public|Status-bar quota used/remaining. DeepSeek and GLM peak/off-peak gauges with countdowns. M

## 星数曲线

```mermaid
xychart-beta
    title "apoapostolov/hermes-agent-awesome-plugins 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 34 --> 67
    line [36, 50, 51, 52, 53, 54, 56, 57, 58, 59, 60, 62, 63, 64, 65]
```

2026-11-07 36 → 2026-12-07 65（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6eb1abe2ed79` · [字段定义](../../DATASET.md)*
