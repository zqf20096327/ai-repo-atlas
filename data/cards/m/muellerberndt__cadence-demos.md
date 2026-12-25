# muellerberndt/cadence-demos

⭐ 22 · Python · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/muellerberndt/cadence-demos) · [官网](https://cadence.floatingpragma.ai/) · 个人维护

**在浏览器中实时演示 Cadence 神经网络持续学习的示例集**

Cadence 神经网络库的示例应用集合：同一套脑设计驱动十余个演示（玩 Freedoom/Tron/Connect Four、机械臂自适应、室内地图记忆、摄像头教学问答等），在浏览器中通过 Pyodide 运行库本体并实时 settles 出动作。每个演示标注其学习机制、运行库版本与证据，并与前馈网络逐项对比（ settlement vs 单次前传、局部修复 vs 反向传播）。README 声明处于早期研究阶段，示例为有界的机制展示而非完整配方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 十余个浏览器内实时演示，覆盖游戏、机器人、地图与视觉追踪
- 每个演示声明其学习规则、运行库版本与对照实验证据
- 与前馈深度网络的结构化对照表（前传/双向 settle、监督更新/局部修复）
- 静态站点形式部署，含 SHA-256 哈希清单校验

## 适用场景

- 在浏览器里观察一个脑边玩边学的过程
- 对比 Cadence settle 机制与常规前馈网络的行为差异
- 按共享标准评估各演示的学习与修复机制

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3:  Cadence live demos: one brain design that sees, moves, plays and keeps learning. A Cadence brain plays the first le
> L104: |Tron · live|**Strong play, settled in real time.** A deep Cadence brain sees the whole arena and settles on every

## 星数曲线

```mermaid
xychart-beta
    title "muellerberndt/cadence-demos 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-20", "2026-12-25"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-26 21 → 2026-12-25 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `4ea1c8c80f4a` · [字段定义](../../DATASET.md)*
