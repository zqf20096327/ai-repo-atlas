# Mr-Skeleton-Max/Folio

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Mr-Skeleton-Max/Folio) · [官网](https://doi.org/10.5281/zenodo.25587950) · 个人维护

**用 SSD 存 KV 的稀疏注意力实现，支持超长上下文训练推理**

一种基于 SSD 的稀疏注意力机制实现：索引与深度 KV 存档存于磁盘，每步解码最多读取 80 KiB，支持在 Ascend 910B、NVIDIA CUDA 和 Apple Metal 后端加载已发布检查点并做梯度更新。README 给出从 8k 到 1M 上下文的训练吞吐数据与论文复现流程，需 Python 3.10+，CUDA 后端需 C++17 编译器与 nvcc，Ascend 后端需 CANN 与 torch_npu。代码与权重以 Apache 2.0 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 索引与 KV 存档存于 SSD，每步解码最多读取 80 KiB
- 支持 Ascend 910B、CUDA、MPS 三种后端运行
- 提供论文结果复现脚本与数值校验命令
- 在 1M 上下文下报告单卡训练吞吐与峰值显存数据

## 适用场景

- 在有限 GPU 显存上训练或推理超长上下文模型
- 复现论文中的长序列基准与数值结果
- 在 Ascend 或消费级设备上加载 Folio 检查点做实验

## 场景标签

`推理引擎` `微调` · 领域:训练与推理

## 证据(README 行号)

> L10: How much history must a model read to generate one token? Folio stores the index and deep key–value archive on SSD.
> L71: Install PyTorch for your device and a C++17 compiler. CUDA also requires nvcc. The MPS build compiles Metal shaders

## 星数曲线

```mermaid
xychart-beta
    title "Mr-Skeleton-Max/Folio 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-27 3 → 2026-12-30 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `5a425a4a728a` · [字段定义](../../DATASET.md)*
