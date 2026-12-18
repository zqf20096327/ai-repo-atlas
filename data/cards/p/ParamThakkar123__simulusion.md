# ParamThakkar123/simulusion

⭐ 49 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ParamThakkar123/simulusion) · [官网](https://simulusion.co/docs) · 个人维护

**研究者的 PyTorch 世界模型库：统一 API 训练与部署多种算法**

以统一 PyTorch API 收录世界模型主要算法族（Dreamer v1-v3、PlaNet、IRIS、JEPA、DIAMOND、DiT、Genie），通过 create_config/create_model/make_env 工厂调用，可下钻到编码器、解码器与潜动力学骨干自行组合架构。内置 Gym/Gymnasium、DMC、MuJoCo、Brax、Atari、Unity ML-Agents 环境适配器与 ONNX/TorchScript/TensorRT 导出；支持 YAML 运行配置、LeRobot 机器人数据读取、可自托管的训练监控平台。从 PyPI 安装，依赖 PyTorch。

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

- 14 个算法注册表条目，统一 WorldModel 协议与共享 Trainer
- 环境适配器（Gym/DMC/MuJoCo/Brax/Atari/Unity ML-Agents）内置
- 支持 ONNX / TorchScript / TensorRT 导出
- 每个模型自带可在笔记本 GPU 上从头训练的 demo，检查点发布在 Hugging Face Hub

## 适用场景

- 在相同代码路径下对比多种 model-based RL 算法
- 从录制片段（含 LeRobot 机器人数据）训练世界模型
- 自托管训练仪表盘跟踪指标与想象回放
- 组合编码器/解码器/动力学模块搭建自定义世界模型

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9:  Modular PyTorch library for world models — many algorithms, one consistent API.
> L14: **Simulusion brings the major world-model families together under a single PyTorch API.** Train Dreamer, PlaNet, JE
> L143: - Unified interfaces across world-model algorithms: one `WorldModel` protocol,

## 星数曲线

```mermaid
xychart-beta
    title "ParamThakkar123/simulusion 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-12-02", "2026-12-18"]
    y-axis "stars" 44 --> 49
    line [45, 46, 47, 48, 48]
```

2026-11-19 45 → 2026-12-18 48（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c760c1615e54` · [字段定义](../../DATASET.md)*
