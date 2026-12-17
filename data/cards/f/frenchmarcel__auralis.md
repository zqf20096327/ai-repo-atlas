# frenchmarcel/auralis

⭐ 106 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/frenchmarcel/auralis) · [官网](https://auralis.readthedocs.io) · 个人维护

**混合声学可听化引擎：模拟房间与户外场景的声音供聆听**

Auralis 用波动求解器处理低频、光线追踪处理高频，对室内或户外场景做声学仿真并渲染出可听结果（双耳渲染示例含维也纳音乐厅的莫扎特交响曲）。提供 Python API、命令行（ISO 3382 参数计算、材料库检索）与浏览器 Web 应用。安装时需 C++ 编译器构建原生库，检测到 nvcc 时构建 GPU 库。仿真结果对照 TU Berlin 的 BRAS 基准与真实测量验证，数据来自 BRAS 且不针对测量调参。代码 MIT 许可，数据另有许可条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 低频波动求解 + 高频光线追踪的混合仿真路径
- 提供 Python API、命令行工具与浏览器 Web 应用
- 对照 BRAS 基准验证并公布各场景误差与复现命令
- 内置材料库检索（auralis materials）

## 适用场景

- 设计前预听房间或音乐厅的声学效果
- 计算任意冲激响应的 ISO 3382 声学参数
- 检索与评估声学材料的吸声数据
- 在 CPU 上以教程笔记本学习声学仿真

## 场景标签

 · 领域:声学/科学仿真

## 证据(README 行号)

> L8: Auralis simulates how a room or an outdoor scene sounds, and lets you listen
> L9: to it. A wave solver handles the low frequencies and ray tracing the high ones.

## 星数曲线

```mermaid
xychart-beta
    title "frenchmarcel/auralis 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 117
    line [3, 5, 106, 107, 106, 106]
```

2026-11-27 3 → 2026-12-17 106（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `065f9270c768` · [字段定义](../../DATASET.md)*
