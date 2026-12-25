# luangrezende/neural-network-circuit-game

⭐ 26 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/luangrezende/neural-network-circuit-game) · [官网](https://github.com/luangrezende/neural-network-circuit-game/releases) · 个人维护

**用四种进化算法观览 80 辆车学会开赛道的教学模拟**

纯 Python+NumPy（约 2,600 行，不用深度学习框架）实现的驾驶学习模拟：每辆车是 8-14-2 固定结构的小神经网络，读取 7 个距离传感器，无反向传播，权重只靠复制/混合/加噪声更新。运行中可按 1-4 键切换随机搜索、爬山、遗传算法、进化策略四种算法并对比效果，内置 Interlagos 赛道与自绘赛道编辑器，benchmark.py 可无窗口复现基准结果。定位为可阅读观看的业余项目，作者明言实际项目应使用 NEAT-Python 或 ML-Agents。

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

- 运行中按 1-4 键切换四种学习算法，共享赛道与评分
- 固定 8-14-2 神经网络、156 个权重，无反向传播
- 提供无窗口 benchmark.py 与多种子基准数据表
- track_editor.py 自绘赛道并保存为 JSON

## 适用场景

- 直观观看不同进化/搜索算法如何逐代改进驾驶行为
- 教学演示无反向传播的权重更新机制
- 复现基准对比四种算法在同一赛道的表现
- 自绘赛道测试学习算法泛化

## 场景标签

 · 领域:机器学习教育/模拟

## 证据(README 行号)

> L5: Watch 80 cars learn to drive Interlagos, or a track you draw, and switch between four learning algorithms while it
> L28: Every car is a small neural network reading seven distance sensors. The whole population drives at once; when the

## 星数曲线

```mermaid
xychart-beta
    title "luangrezende/neural-network-circuit-game 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-25"]
    y-axis "stars" 19 --> 27
    line [20, 21, 23, 24, 25, 26, 26]
```

2026-11-26 20 → 2026-12-25 26（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b7da476b64ce` · [字段定义](../../DATASET.md)*
