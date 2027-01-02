# BrendanH18/OpenStreetDrive

⭐ 19 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/BrendanH18/OpenStreetDrive) · [官网](https://brendanh18.github.io/OpenStreetDrive/) · 个人维护

**基于 OpenStreetMap 的 3D 驾驶模拟器与 LLM 驾驶决策基准**

开源 3D 驾驶模拟与基准平台，路网数据来自 OpenStreetMap，覆盖加拿大 11 个城市的 12 个街区，提供自由驾驶、60 个挑战、复合驾驶与路考四类玩法。自动化驱动共享相同的观测、候选动作与车辆控制器，以 650ms（危险时 250ms）周期执行感知—预测—选择循环；可由确定性 Rules 驱动器、决策模型、语言模型或自定义 agent 接管。内置带记分与回放的排行榜，仅限模拟用途，明确禁止连接真实车辆。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一观测/动作空间的 sense–predict–choose 循环，支持 Rules、决策模型、LLM 与自定义 agent 四类驱动器
- guarded/open 双赛道：guarded 移除违规动作，open 仅标记由驱动器自担的违规选择（flagged choices）
- 60 个挑战、复合驾驶、Class 5/G2 式路考，同一驱动器起点条件一致
- Replay Studio 剪辑、双机位回放、最长两分钟倒带接管，AI eyes 面板解释动作排除原因

## 适用场景

- 在相同起始条件下对比不同 LLM 驱动器在驾驶挑战中的通过率与成本
- 研究者评估自研决策模型或 agent 在带道路规则约束的驾驶任务上的表现
- 亲自驾驶并与 AI 驱动器的决策回放做对照
- 在不同天气与时段条件下回放模型驾驶录像

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3: Drive Canadian streets in 3D and compare your decisions with an AI driver’s. OpenStreetDrive is an open-source simul
> L36: Every automated driver gets the same observations, candidate manoeuvres and vehicle controller. The simulation repe
> L40: 3. **Choose.** A deterministic Rules driver, a decision model, a language model or your own agent chooses a manoeuv

## 星数曲线

```mermaid
xychart-beta
    title "BrendanH18/OpenStreetDrive 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-12-04 15 → 2027-01-02 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `2542c2ddc631` · [字段定义](../../DATASET.md)*
