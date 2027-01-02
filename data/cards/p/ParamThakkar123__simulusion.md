# ParamThakkar123/simulusion

⭐ 49 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ParamThakkar123/simulusion) · [官网](https://www.simulusion.co/docs) · 个人维护

**统一 API 训练多种世界模型的 PyTorch 研究库**

以单一 PyTorch API 收录多类世界模型算法（Dreamer 系列、PlaNet、IRIS、JEPA、DIAMOND、DiT、Genie 等），通过统一工厂函数创建模型，并提供可组合的编码器、解码器与 latent-dynamics 骨干。内置 Gym/Gymnasium、DeepMind Control、MuJoCo、Brax、Atari、Unity ML-Agents 环境适配器，支持 ONNX/TorchScript/TensorRT 导出、YAML 训练配置、LeRobot 数据读取与 checkpoint 复现记录。发布于 PyPI，每个算法附带 Colab 训练笔记本。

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

- 统一 WorldModel 协议与 Trainer，一个 YAML 配置管理所有算法的训练
- 内置多环境适配器（Gym/Gymnasium、DMC、MuJoCo、Brax、Atari、Unity ML-Agents）
- 支持 ONNX/TorchScript/TensorRT 导出
- 可从 LeRobot 格式机器人数据训练无 agent 的世界模型

## 适用场景

- 在同一代码框架下对比多种 model-based RL 算法
- 在自己的环境录制数据上训练世界模型
- 在免费 Colab GPU 上复现各算法演示

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9:  Modular PyTorch library for world models — many algorithms, one consistent API.
> L14: **Simulusion brings the major world-model families together under a single PyTorch API.** Train Dreamer, PlaNet, JE

## 星数曲线

```mermaid
xychart-beta
    title "ParamThakkar123/simulusion 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-19", "2027-01-02"]
    y-axis "stars" 47 --> 50
    line [48, 49, 49]
```

2026-12-03 48 → 2027-01-02 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `485f40f2c046` · [字段定义](../../DATASET.md)*
