# Ann-Diana/neurontrail

⭐ 6 · 推送 2026-11-30 · [GitHub](https://github.com/Ann-Diana/neurontrail) · [官网](https://neurontrail.app/en/) · 个人维护

**浏览器交互实验室：改动真实训练好的小神经网络并观察结果**

一个交互式网页实验室：内置一个预先训练好的小型神经网络（7 传感器→8 神经元→3 动作，91 个学习参数），驱动带摆动负载的车辆。用户修改网络中的单个数值，系统在服务端逐步重新计算对照行驶，并以真实网络数值分步解释结果原因。提供多个任务（负载保存、多起点泛化验证）与神经元细节查看器，支持浏览器与手机访问，无需注册。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置真实预训练网络：7 传感器→8 神经元→3 动作，91 个权重/偏置
- 服务端逐步实时计算每次测试行驶，非预录动画
- 点选任意传感器/神经元/动作查看其输入反应与投票
- 每次测试后用网络真实数值分步解释成败原因

## 适用场景

- 直观理解单个权重如何改变神经网络决策
- 验证对权重的修改能否在多个不同起点下泛化
- 零基础入门观察小型网络的内部数值与行为

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: **A hands-on lab where you change a real, trained neural network and see what happens.**
> L27: - **7 sensors → 8 neurons → 3 actions** (brake, coast, accelerate)
> L30: - **Every test drive is computed afresh.** The server calculates both drives step by step with the network – none o

## 星数曲线

```mermaid
xychart-beta
    title "Ann-Diana/neurontrail 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-15", "2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-02 3 → 2026-12-24 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `df611c0e7b9d` · [字段定义](../../DATASET.md)*
