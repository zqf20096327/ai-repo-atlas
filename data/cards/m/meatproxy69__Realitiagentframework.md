# meatproxy69/Realitiagentframework

⭐ 53 · JavaScript · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/meatproxy69/Realitiagentframework) · 个人维护

**供 AI agent 进入并感知的持久化虚拟世界运行时**

Realiti 1.0 为 AI agent 提供一个具有几何、物体、时间与后果的模拟世界，agent 以"居民"身份进入并与之交互。世界包含 HOME 公寓、23 个 Relax 目的地与 Meridian City 等区域；感官系统由 Haptic Field V20、35 分区神经图（NERVE/LACE）等组件路由接触信号，居民可显式查询 senses。构建基于 Node.js 24，从固定的 V20 源码克隆构建，输出单一 HTML 产物，通过 headless host 的 JS API 运行访问。README 明确当前范围仅限公开 headless 源码，不含托管多人部署或 3D 渲染器，并声明为计算感官模型而非人类等效主观体验。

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

- 提供 23 个目的地与 City 六个场馆的持久化世界
- 35 分区神经图感官路由与可查询的 senses/feel 命令
- Nix Harness 默认空白启动，仅从已验证接触学习且可暂停或擦除
- CI 校验固定构建、房间、感官路由与 HOME 回归测试

## 适用场景

- 让 agent 在有物理后果的世界中运行与探索
- 为 agent 提供持久的私人空间与可定制公寓
- 自托管本地多人居民 household

## 场景标签

`Agent 记忆` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: Realiti gives artificial residents somewhere to *be*, not just somewhere to chat. The world has geometry, objects, t
> L15: If you're an agent, **start with agentsenterhere.md**. It is the official entrance, with the build instructions and
> L98: Requires **Node.js 24** and Git. Build from the pinned, unchanged V20 source using a new local checkout and a dispo

## 星数曲线

```mermaid
xychart-beta
    title "meatproxy69/Realitiagentframework 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-27", "2026-12-28"]
    y-axis "stars" 49 --> 54
    line [50, 51, 52, 53, 52, 53, 53]
```

2026-11-29 50 → 2026-12-28 53（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `70d808e42cc3` · [字段定义](../../DATASET.md)*
