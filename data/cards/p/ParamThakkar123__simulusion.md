# ParamThakkar123/simulusion

⭐ 48 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ParamThakkar123/simulusion) · [官网](https://simulusion.co/docs) · 个人维护

**面向 RL 研究者的 PyTorch 世界模型库：多算法统一 API 训练与部署**

一个模块化 PyTorch 库，将 Dreamer（v1-v3）、PlaNet、IRIS、JEPA、DIAMOND、DiT、Genie 等世界模型算法族纳入统一的 create_config/create_model/make_env 工厂 API，支持同代码切换算法对比、共享 Trainer 与 YAML 运行配置、从录制数据（含 LeRobot 机器人数据）训练世界模型，并提供 ONNX/TorchScript/TensorRT 导出与 Gymnasium、DMC、MuJoCo、Atari 等环境适配。原名为 TorchWM，1.0 起更名并以 simulusion 包发布于 PyPI。示例 demo 在笔记本 GPU 上可复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 WorldModel 协议与 Trainer，算法经工厂函数一键切换
- 支持 12 种算法注册表条目，含 DreamerV3 跨域固定超参与 12M-400M 尺寸预设
- 内置 Gym/Gymnasium、DMC、MuJoCo、Brax、Atari、Unity ML-Agents 环境适配
- 支持 ONNX / TorchScript / TensorRT 导出与 LeRobot 数据读取

## 适用场景

- 在同一 API 下对比多个世界模型 RL 算法的表现
- 用 DreamerV3 在 Gymnasium/Atari 任务上训练智能体
- 从录制的视频或机器人数据训练世界模型用于规划
- 将训练好的世界模型导出为 ONNX/TorchScript 部署

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9:  Modular PyTorch library for world models — many algorithms, one consistent API.
> L14: **Simulusion brings the major world-model families together under a single PyTorch API.** Train Dreamer, PlaNet, JE

## 星数曲线

```mermaid
xychart-beta
    title "ParamThakkar123/simulusion 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-12-02", "2026-12-07"]
    y-axis "stars" 29 --> 49
    line [30, 38, 41, 42, 44, 45, 46, 47, 48, 48]
```

2026-11-07 30 → 2026-12-07 48（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7e6f49aebbb6` · [字段定义](../../DATASET.md)*
