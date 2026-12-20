# timothystewart6/vllm-gb10

⭐ 66 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/timothystewart6/vllm-gb10) · 个人维护

**为 NVIDIA DGX Spark (GB10) 提供经真机验证的 vLLM Docker 镜像**

面向 NVIDIA DGX Spark（GB10 / sm_121a）的 vLLM Docker 镜像发行版，采用 upstream-first 策略，紧跟 vLLM 及其依赖栈而不维护独立分支。构建输入以 commit SHA、digest 或精确版本锁定（CUDA 基础镜像、PyTorch、NCCL、FlashInfer、vLLM），每次发布前在 DGX Spark 上对模型目录执行真实请求验证并发布基准数据。仅支持 linux/arm64，不在 x86 或其他 GPU 架构上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次发布前在 DGX Spark 真机上对模型目录执行功能验证与基准测试
- 构建输入按 commit SHA/digest/精确版本锁定，发布页记录完整组件栈
- 验证矩阵覆盖 dense、MoE、Mamba、多模态、推理、工具调用、NVFP4、FP8 KV cache、投机解码
- 提供不可变版本标签与 latest 标签的验证晋升机制

## 适用场景

- 在 DGX Spark 上以 Docker 方式部署 vLLM 推理服务
- 需要可复现构建输入与发布验证数据的推理环境
- 搭建两节点 Ray 集群推理部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: Docker image for the **NVIDIA DGX Spark (GB10 / sm_121a)**, verified against
> L14: The project takes an upstream-first approach, tracking vLLM and its dependency
> L29: > The image targets `linux/arm64` with `TORCH_CUDA_ARCH_LIST=12.1a`. It will not

## 星数曲线

```mermaid
xychart-beta
    title "timothystewart6/vllm-gb10 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-17", "2026-12-20"]
    y-axis "stars" 61 --> 67
    line [62, 63, 64, 65, 66, 66]
```

2026-11-21 62 → 2026-12-20 66（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8049a9c49731` · [字段定义](../../DATASET.md)*
