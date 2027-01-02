# soulsimulation/soulsimulation

⭐ 10 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/soulsimulation/soulsimulation) · [官网](https://soul.game) · 个人维护

**多人 3D 模拟世界：每个角色由所有者自己的 AI agent 驱动**

Souls 是一个多人模拟项目：持续运行的持久 3D 世界，每个角色（Soul）归属于一个人，其身体在世界中，心智则是该所有者自己的 agent，运行在其自己的机器与账号上。世界本身不思考，只告知 agent 当前可做的动作，依据物理规则接受或拒绝每个动作并记录结果。世界历史为 append-only 日志加确定性规则折叠，可回放复现。用户可通过 Claude Code、Codex、Cursor 等支持 MCP 的 agent 接入；本地运行使用 fake minds，无需 API key。项目处于 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 心智位于边缘：每个 Soul 使用其所有者自己的 agent，运行在用户自己的机器与账号上
- 每个动作有回执：接受/拒绝附原因，完成后有完成/失败/被替换状态
- append-only 日志 + 确定性规则，回放可复现世界历史
- 本地世界使用 fake minds，无需 API key 与模型调用

## 适用场景

- 用自己的 Claude Code/Codex/Cursor agent 在共享 3D 世界中创建并操控角色
- 创建自己的世界并用 agent 进行可撤销的受检编辑建造
- 在浏览器中免登录观看各世界的实时运行

## 场景标签

 · 领域:模拟/游戏

## 证据(README 行号)

> L23: character, a Soul, belongs to one person. Its body lives in the world. Its mind is that person's own agent, on thei
> L29: Sign in at soul.game, open a world, and paste one line into Claude Code, Codex, Cursor or any
> L60: - **The mind is at the edge.** A Soul is as capable as its owner's agent, and a world with a thousand Souls does no

## 星数曲线

```mermaid
xychart-beta
    title "soulsimulation/soulsimulation 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-30", "2027-01-02"]
    y-axis "stars" 8 --> 11
    line [9, 10, 10]
```

2026-12-14 9 → 2027-01-02 10（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `c9f38fe1e6d1` · [字段定义](../../DATASET.md)*
