# microsoft/hummingbird

⭐ 3,557 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/microsoft/hummingbird) · 组织维护

**把传统 ML 模型编译为张量计算以加速推理的库**

微软出品的 Python 库：将已训练的传统机器学习模型（scikit-learn 决策树/随机森林、LightGBM、XGBoost）重配置为张量算子，编译到 PyTorch、TorchScript、ONNX 和 TVM 后端，以利用向量化与 GPU 执行加速推理。提供遵循 Sklearn API 的统一推理接口，可在不改动推理代码的情况下替换 Sklearn 模型，并可通过 TorchServe 部署。依赖 PyTorch >= 1.6，经 pip 安装，支持 Python 3.9-3.11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将树模型（决策树/随机森林/LightGBM/XGBoost）编译为 PyTorch、TorchScript、ONNX、TVM 张量计算
- 统一推理 API 遵循 Sklearn 接口，推理代码无需改动即可替换模型
- 支持 GEMM 等多种树转换策略
- 转换后可用 TorchServe 进行服务化部署

## 适用场景

- 加速 scikit-learn/XGBoost/LightGBM 模型的线上推理
- 借助 GPU 运行传统 ML 模型
- 用 TorchServe 统一服务传统模型与神经网络模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: *Hummingbird* is a library for compiling trained traditional ML models into tensor computations. *Hummingbird* allo
> L12: Currently, you can use *Hummingbird* to convert your trained traditional ML models into PyTorch, TorchScript, ONNX,
> L39: Hummingbird requires PyTorch >= 1.6.0. Please go here for instructions on how to install PyTorch based on your plat

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/hummingbird 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-05"]
    y-axis "stars" 3551 --> 3558
    line [3552, 3553, 3552, 3553, 3554, 3555, 3556, 3557, 3557]
```

2026-11-02 3,552 → 2026-12-05 3,557（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `66f6b16aa8dd` · [字段定义](../../DATASET.md)*
