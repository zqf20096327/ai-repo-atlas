# ParamThakkar123/simulusion

⭐ 49 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ParamThakkar123/simulusion) · [官网](https://www.simulusion.co/docs) · 个人维护

**模块化 PyTorch 世界模型库：统一 API 训练与部署多种世界模型**

将 Dreamer、PlaNet、JEPA、IRIS、DIAMOND、DiT、Genie 等世界模型算法族整合在同一 PyTorch 接口下，通过 create_config/create_model 工厂调用，也可拆用编码器、解码器与潜在动力学组件自行组合。内置 Gym/Gymnasium、DeepMind Control、MuJoCo、Brax、Atari、Unity ML-Agents 环境适配器与 ONNX/TorchScript/TensorRT 导出；支持 YAML 运行配置、从录制数据（含 LeRobot 机器人数据）离线训练世界模型，以及自托管的训练看板。模型可在笔记本 GPU 上从头训练演示。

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

- 统一 WorldModel 协议与 Trainer，一套 YAML 配置覆盖各算法族
- 支持从录制片段与 LeRobot 转换的机器人数据离线训练世界模型
- 内置环境适配器与 ONNX/TorchScript/TensorRT 导出
- 训练看板记录想象回放与真实片段的 PSNR 对比

## 适用场景

- 在同一套代码下切换与对比不同世界模型算法
- 在 Atari、DMC、MuJoCo 等环境中训练 model-based RL 智能体
- 用机器人录制数据离线训练世界模型后做目标图像规划

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9:  Modular PyTorch library for world models — many algorithms, one consistent API.
> L14: **Simulusion brings the major world-model families together under a single PyTorch API.** Train Dreamer, PlaNet, JE
> L168: |`dreamer`|**Dreamer**|Model-based RL with latent dynamics (alias for `dreamer-v1`)|Imagination, actor-critic|

## 星数曲线

```mermaid
xychart-beta
    title "ParamThakkar123/simulusion 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-19", "2026-12-26"]
    y-axis "stars" 46 --> 50
    line [47, 48, 49, 49]
```

2026-11-27 47 → 2026-12-26 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4acb613f77dc` · [字段定义](../../DATASET.md)*
