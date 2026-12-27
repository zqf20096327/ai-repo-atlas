# apoapostolov/hermes-agent-awesome-plugins

⭐ 73 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/apoapostolov/hermes-agent-awesome-plugins) · 个人维护

**为 Hermes Agent 提供的 27 个插件包，覆盖配额、会话与记忆管理**

面向 Hermes Desktop 与 CLI 工作流的 Python/JavaScript 插件集合，共 27 个插件、其中 25 个有公开版。功能包括统一查看各模型服务商的配额余量与轮换、停滞工具中断控制、推理与迭代预算计量、会话外观/置顶/滚动、记忆写入审批队列、RSS 阅读器等。仓库分 personal 与 public 两棵树：personal 版可触及 Desktop 内部，Desktop 更新可能失效；public 版遵循插件 SDK 合约。MIT 许可，通过 hermes plugins install 命令安装。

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

- Provider Status 支持 17 家服务商的配额展示、多账号与低配额轮换
- 记忆写入需经 Approve/Reject 审批队列确认
- personal/public 双版本：SDK 合约版与触及 Desktop 内部版分离
- Twenty-one plugins 由 hermes-pack.yaml 按 SHA 固定，可复现安装

## 适用场景

- 统一监控多家 LLM 服务商的配额使用与重置窗口
- 审批 agent 的记忆写入，避免自动落盘
- 长会话中控制迭代与推理预算
- 在 Hermes 里搭建自有的电台与 RSS 阅读界面

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Plugins for Hermes Desktop: provider limits, long sessions, feeds, memory, the Windows desktop itself, and the agen
> L72: |Provider Status · public|Status-bar quota used/remaining. DeepSeek and GLM peak/off-peak gauges with countdowns. M

## 星数曲线

```mermaid
xychart-beta
    title "apoapostolov/hermes-agent-awesome-plugins 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 58 --> 74
    line [59, 60, 62, 63, 64, 65, 68, 67, 68, 69, 71, 73, 73]
```

2026-11-28 59 → 2026-12-27 73（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8e4059e72f95` · [字段定义](../../DATASET.md)*
