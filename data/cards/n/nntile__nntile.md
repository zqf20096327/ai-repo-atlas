# nntile/nntile

⭐ 58 · C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/nntile/nntile) · 组织维护

**面向开发者的大神经网络任务式并行训练框架**

NNTile 是一个训练大型神经网络的框架，采用任务式并行范式，将计算动态分布到可用硬件资源并异步搬运数据。2.0 版本运行在 NNHaul 后端上，仅支持单 GPU CUDA，使用 chunk 寻址的 kernel。产品形态为可安装的 torch_nntile pip wheel（需自行 CMake 构建）及 libnntile/libtorch_nntile 库；无 CPU 与 macOS wheel，需 CUDA 12.x 且算力 7.0+。支持在 device="nntile" 上运行 PyTorch autograd 模型，并提供延迟图捕获接口。由 Skoltech 与 AIRI 人员开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务式并行范式，动态分布计算并异步搬运数据
- 支持 device="nntile" 运行 PyTorch autograd 模型（PrivateUse1 dispatcher）
- compile_graph()/run()/wait() 延迟图捕获，训练阶段录制后流水线重放
- chunked tile 存储使大激活保持在有界 GPU arena 内

## 适用场景

- 在单张 CUDA GPU 上训练或微调 transformer 语言模型
- 将现有 PyTorch autograd 模型通过 torch_nntile 在 NNTile 后端运行
- 对训练阶段做图录制与流水线化重放

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: **NNTile** is a framework for training large neural networks. It relies on a
> L33: NNTile 2.0 is CUDA-only and NNHaul-only (see

## 星数曲线

```mermaid
xychart-beta
    title "nntile/nntile 星数(近 3 点)"
    x-axis ["2026-11-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 56 --> 59
    line [57, 58, 58]
```

2026-11-02 57 → 2026-12-05 58（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `aade18b38597` · [字段定义](../../DATASET.md)*
