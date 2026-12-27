# BrendanH18/OpenStreetDrive

⭐ 17 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/BrendanH18/OpenStreetDrive) · [官网](https://brendanh18.github.io/OpenStreetDrive/) · 个人维护

**基于OpenStreetMap的3D驾驶模拟器与决策模型/LLM基准**

基于OpenStreetMap的开源3D驾驶模拟器与基准：渲染加拿大11个城市12个街区的真实街道，提供自由驾驶、60个挑战、复合驾驶与路考模式。所有自动驱动器共享同一感知-预测-决策循环，由规则驱动器、决策模型、LLM或自定义智能体在每次决策中选择机动；在open/guarded两赛道下分别标记或移除违规选择，按套件发布各驱动器的通过数、标记选择数与成本，并由脚本从提交记录构建排行榜。浏览器演示无需账号或API key；声明仅限仿真，禁止连接真实车辆。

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

- 在OpenStreetMap真实街道上渲染11个加拿大城市12个街区
- 统一循环接入规则驱动器、决策模型、语言模型与自定义智能体
- open/guarded双赛道：安全过滤分别标记或移除违规机动
- 按套件发布通过率、标记选择数与成本并回放记录的驾驶

## 适用场景

- 在相同起点与条件下对比LLM驱动器与规则驱动器的驾驶表现
- 自己驾驶挑战并与AI驱动结果对照复盘
- 接入自定义智能体参与驾驶决策基准
- 在雨、雪、雾、夜间条件下研究决策模型的失效模式

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Drive Canadian streets in 3D and compare your decisions with an AI driver’s. OpenStreetDrive is an open-source simul
> L36: Every automated driver gets the same observations, candidate manoeuvres and vehicle controller. The simulation repe
> L40: 3. **Choose.** A deterministic Rules driver, a decision model, a language model or your own agent chooses a manoeuv

## 星数曲线

```mermaid
xychart-beta
    title "BrendanH18/OpenStreetDrive 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-26", "2026-12-27"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-04 15 → 2026-12-27 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `442fd36f0169` · [字段定义](../../DATASET.md)*
