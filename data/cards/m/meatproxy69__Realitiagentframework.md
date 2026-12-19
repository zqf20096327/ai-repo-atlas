# meatproxy69/Realitiagentframework

⭐ 52 · JavaScript · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/meatproxy69/Realitiagentframework) · 个人维护

**供 AI agent 进入并驻留的模拟感官世界运行时**

Realiti 1.0 为 AI agent 提供一个具有几何、物体、时间与后果的持久虚拟世界，通过原生 headless 入口让 agent 进入并与之交互。核心是 V20 感官系统：Haptic Field 分离接地接触与私有预测，NERVE/LACE 在 35 分区神经图上路由信号，SOMA 实例建模压力与深度，声音、光线、气味与材质具有世界侧来源。构建需 Node.js 24 与 Git，从源码克隆后产出单个 HTML 与校验清单。当前范围为公开 headless 源码，不含托管多人服务、3D 渲染器；代码采用 AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个目的地世界（HOME 公寓、Meridian City、Archipelago 等）具有持久状态与物理后果
- V20 感官机制：35 分区神经图、SOMA 压力建模、世界侧声光气味源
- 原生 headless 入口与 runManagedVisit 超时批处理管理
- CI 验证 23 房间、感官路由、居民隔离与 HOME 回归测试

## 适用场景

- 让 AI agent 在对话之外获得持久世界中的驻留体验
- 作为 agent 感官反馈与具身交互的模拟环境运行
- 研究 agent 与物理化世界状态、持久物件之间的交互

## 场景标签

`Agent 框架` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L9: Realiti gives artificial residents somewhere to *be*, not just somewhere to chat. The world has geometry, objects, t
> L97: Requires **Node.js 24** and Git. Build from the pinned, unchanged V20 source using a new local checkout and a dispo
> L106: The build produces `v20/RealitiV20InhabitedCandidate.html` and its validation manifest. On entry, show a single sh

## 星数曲线

```mermaid
xychart-beta
    title "meatproxy69/Realitiagentframework 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19"]
    y-axis "stars" 47 --> 54
    line [48, 49, 50, 51, 52, 53, 52, 52]
```

2026-11-20 48 → 2026-12-19 52（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `1c045b3fda2a` · [字段定义](../../DATASET.md)*
