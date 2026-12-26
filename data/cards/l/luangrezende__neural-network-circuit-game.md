# luangrezende/neural-network-circuit-game

⭐ 26 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/luangrezende/neural-network-circuit-game) · [官网](https://github.com/luangrezende/neural-network-circuit-game/releases) · 个人维护

**用 NumPy 神经网络模拟 80 辆车学习跑赛道的可视化游戏**

以 Python + NumPy 编写的驾驶进化模拟器（约 2,700 行，无深度学习框架）：80 辆车各自携带独立神经网络，用 7 个传感器读取赛道距离，网络输出转向与油门；每代结束后由所选算法根据得分生成下一代种群。内置 Interlagos 赛道，也可自绘赛道，支持运行中切换随机搜索、爬山法、遗传算法、进化策略四种算法，并回放实验。提供 Windows 可执行文件与源码运行两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一赛道下对比四种学习算法（随机搜索/爬山/遗传算法/进化策略）
- 每辆车独立神经网络，7 传感器输入控制转向与油门
- 自绘赛道编辑器与同 seed 实验回放
- 仅依赖 Python/NumPy，无深度学习框架

## 适用场景

- 直观观察不同进化算法在同一任务上的学习过程
- 自绘赛道测试算法在新弯道上的泛化表现
- 相同 seed 下复现实验并对比结果

## 场景标签

 · 领域:机器学习/教学演示

## 证据(README 行号)

> L11: - Compare random search, hill climbing, a genetic algorithm and an evolution strategy on the same track.
> L34: Each car has its own neural network. Seven sensors measure the distance to the edge of the track. The network choos

## 星数曲线

```mermaid
xychart-beta
    title "luangrezende/neural-network-circuit-game 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-26"]
    y-axis "stars" 19 --> 27
    line [20, 21, 23, 24, 25, 26, 26]
```

2026-11-27 20 → 2026-12-26 26（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7f954308a043` · [字段定义](../../DATASET.md)*
