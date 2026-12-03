# ParamThakkar123/simulusion

⭐ 48 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/ParamThakkar123/simulusion) · [官网](https://simulusion.co/docs) · 个人维护

**统一 PyTorch API 训练和部署多种世界模型的模块化库**

以统一 PyTorch API 聚合多个世界模型家族的模块化库：通过 create_config/create_model/make_env 工厂训练 Dreamer V1-V3、PlaNet、IRIS、JEPA、DIAMOND、DiT、Genie 等 13 个注册算法，也可用其编码器、解码器与 latent-dynamics 骨干自行组合架构。提供 Gym/Gymnasium、DeepMind Control、MuJoCo、Brax、Atari、Unity ML-Agents 环境适配，支持 ONNX/TorchScript/TensorRT 导出、YAML 统一训练配置、从 LeRobot 转换的机器人数据训练、检查点复现（run.json 记录 git commit 与包版本）。面向研究者与 RL 开发者。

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

- 13 个世界模型算法注册表，同一工厂 API 可切换对比
- 统一 Trainer 与 YAML 运行配置，支持恢复训练与检查点
- 环境适配覆盖 Gym/DMC/MuJoCo/Brax/Atari/Unity ML-Agents
- 支持 ONNX/TorchScript/TensorRT 导出与 LeRobot 数据读取

## 适用场景

- 在同一代码框架下对比不同世界模型算法
- 基于模型强化学习训练像素控制策略
- 从录制的视频或机器人数据训练世界模型
- 将训练好的模型导出为 ONNX/TorchScript 部署

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9:  Modular PyTorch library for world models — many algorithms, one consistent API.
> L14: **Simulusion brings the major world-model families together under a single PyTorch API.** Train Dreamer, PlaNet, JE

## 星数曲线

```mermaid
xychart-beta
    title "ParamThakkar123/simulusion 星数(近 12 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-12-02", "2026-12-03"]
    y-axis "stars" 29 --> 49
    line [31, 32, 30, 38, 41, 42, 44, 45, 46, 47, 48, 48]
```

2026-10-31 31 → 2026-12-03 48（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `d268bc6bd029` · [字段定义](../../DATASET.md)*
