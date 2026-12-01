# apoapostolov/hermes-agent-awesome-plugins

⭐ 60 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/apoapostolov/hermes-agent-awesome-plugins) · 个人维护

**Hermes Agent 桌面与 CLI 的 26 个插件包：配额、会话与内存管理**

为 Nous Research Hermes Agent 提供的插件集合，含 26 个插件（25 个有公开版），用 Python 与 JavaScript 编写。覆盖统一的状态栏供应商配额显示与密钥轮换、每轮推理/迭代预算、停滞工具中断、RSS 阅读器、分阶段内存写入审批、会话外观定制、目录重设计、Windows 无头应用操作等。分 personal（可达 Desktop 内部、随版本可能失效）与 public（遵循插件 SDK 契约）两棵树，pack 内 20 个插件以 hermes-pack.yaml SHA 固定。更新插件后需重启 Hermes Desktop 后端。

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

- Provider Status 支持 17 家供应商配额显示、多账号与低配额/重置日轮换
- Jev Routing 提供每轮模型路由与 reasoning 级别切换
- personal/public 双版本：SDK 契约内目录版与可达 Desktop 内部的个人版
- pack 以 hermes-pack.yaml 固定 20 个插件，可复现安装

## 适用场景

- 在状态栏统一监控各家 LLM API 的配额用量与轮换密钥
- 审批 Agent 对长期记忆的分阶段写入
- 用 RSS 阅读器和电台插件扩展 Hermes 桌面工作流

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Plugins for Hermes Desktop: provider limits, long sessions, feeds, memory, the Windows desktop itself, and the agen
> L75: |Provider Status · public|Status-bar quota used/remaining. DeepSeek and GLM peak/off-peak gauges with countdowns. M

## 星数曲线

```mermaid
xychart-beta
    title "apoapostolov/hermes-agent-awesome-plugins 星数(近 16 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-01"]
    y-axis "stars" 34 --> 62
    line [38, 39, 40, 42, 36, 50, 51, 52, 53, 54, 56, 57, 58, 59, 60, 60]
```

2026-10-29 38 → 2026-12-01 60（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `53b151de8081` · [字段定义](../../DATASET.md)*
