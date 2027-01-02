# MyoHub/myosuite

⭐ 1,349 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/MyoHub/myosuite) · [官网](https://www.myosuite.org) · 组织维护

**基于 MuJoCo 的肌肉骨骼强化学习环境套件**

用 MuJoCo 物理引擎模拟肌肉骨骼模型、并以 Gymnasium API 封装的环境与任务集合，面向生物力学、神经科学、机器学习、运动医学与康复领域的研究者。提供从手指/肘部控制、手部灵巧操作到全身运动跟踪的任务列表，支持 CPU（Stable-Baselines3 的 PPO/SAC/TD3）与 mjlab/MuJoCo Warp GPU 并行训练两种后端，同一 env_id 可跨后端运行；提供运动噪声、疲劳、肌少症等肌肉状态 wrapper 与预训练策略检查点，安装要求 Python 3.10–3.14。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Gymnasium API 封装的肌肉骨骼环境与任务集合，支持按 ID 注册与检索
- CPU（Gymnasium + SB3）与 GPU（mjlab/MuJoCo Warp）双后端，共享同一 env_id
- 疲劳、肌少症、运动噪声、传入神经再生等肌肉状态以 wrapper 形式提供
- 提供 Hugging Face 上的默认训练策略检查点与系列教程 notebook

## 适用场景

- 训练和评估肌肉骨骼运动控制的强化学习策略
- 在带疲劳/噪声等条件的变体环境中对比基线表现
- 生物力学或康复研究中模拟外骨骼与假肢控制任务

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L11: **MyoSuite** is a collection of musculoskeletal environments and tasks simulated with the MuJoCo physics engine. It
> L104: from stable_baselines3 import PPO

## 星数曲线

```mermaid
xychart-beta
    title "MyoHub/myosuite 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1303 --> 1352
    line [1307, 1310, 1311, 1313, 1316, 1320, 1321, 1323, 1324, 1326, 1329, 1330, 1331, 1333, 1335, 1337, 1338, 1339, 1340, 1342, 1345, 1348, 1348]
```

2026-12-03 1,307 → 2027-01-02 1,348（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `dc814a437045` · [字段定义](../../DATASET.md)*
