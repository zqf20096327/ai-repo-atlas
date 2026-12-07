# nntile/nntile

⭐ 58 · C++ · MIT · 推送 2026-12-05 · [GitHub](https://github.com/nntile/nntile) · 组织维护

**面向开发者的大神经网络分布式训练框架**

NNTile 是基于任务并行范式的神经网络训练框架，将计算动态分布到可用硬件资源并异步搬运数据。NNTile 2.0 运行于 NNHaul 后端，仅支持单 GPU CUDA，提供 chunk 寻址内核；通过 CMake 构建 libnntile、libtorch_nntile 及可安装的 torch_nntile pip wheel，支持经 torch_nntile.nn 以 device=nntile 运行 PyTorch autograd 模型，并提供 compile_graph()/run()/wait() 的延迟图捕获机制。由 Skoltech 与 AIRI 人员开发。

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

- 任务并行范式跨硬件资源动态分布计算与异步数据搬运
- torch_nntile pip wheel 经 PrivateUse1 dispatcher 接入 PyTorch autograd
- compile_graph()/run()/wait() 延迟图捕获，以流水线方式重放 GPU 工作
- 分块 tile 存储使大激活保持在有界 GPU arena 内

## 适用场景

- 在单个 CUDA 设备上训练和微调 transformer 语言模型
- 通过 device=nntile 运行已有 PyTorch autograd 模型
- 对训练阶段做图捕获并以流水线 GPU 工作重放

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: **NNTile** is a framework for training large neural networks. It relies on a
> L53: 2. Running PyTorch autograd models through `torch_nntile.nn` on
> L66: |torch_nntile (main: `device=nntile`, PyTorch autograd)|docs/torch_nntile.md|

## 星数曲线

```mermaid
xychart-beta
    title "nntile/nntile 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-12-04", "2026-12-07"]
    y-axis "stars" 56 --> 59
    line [57, 58, 58]
```

2026-11-07 57 → 2026-12-07 58（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d269136a704c` · [字段定义](../../DATASET.md)*
