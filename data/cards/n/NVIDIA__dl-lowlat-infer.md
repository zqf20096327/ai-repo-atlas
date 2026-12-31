# NVIDIA/dl-lowlat-infer

⭐ 18 · Cuda · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/NVIDIA/dl-lowlat-infer) · 组织维护

**NVIDIA 提供的滑动窗口 LSTM 低延迟推理基准与推理运行工具**

NVIDIA 维护的开源项目，实现基于 CUDA 的滑动窗口 LSTM 低延迟推理基准，产出可执行程序 nvLstmInf 与 GEMM 调优工具 nvLstmSingleStepGemmTune，附带 Python 基准编排脚本与模型/数据生成工具。通过 CMake 从源码构建，要求 C++20 编译器与 CUDA Toolkit；支持 FP16 寄存器内核、多实例共 GPU 运行、外部扩展注册模型与采样器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CUDA 实现的 LSTM 推理基准，输出带时间戳的推理结果（.npy）
- nvLstmSingleStepGemmTune 对 cublasLt 算法计时并将最优结果写入缓存
- 支持同一 GPU 运行多个推理实例并做 CPU 核心隔离
- 通过 ModelRegistry 扩展接口在仓库外注册新模型与输入采样器

## 适用场景

- 基准测试滑动窗口 LSTM 在 GPU 上的推理延迟
- 为部署前置调优 cublasLt GEMM 算法并缓存结果
- 在单 GPU 上并行运行多个低延迟 LSTM 推理实例

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L1: # Low Latency inference for sliding window LSTMs
> L76: * `src/cpp/nvlstm_inf`: CUDA based implementation of LSTM Inference
> L21: * a recent version of `gcc` supporting C++20

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/dl-lowlat-infer 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-01 18 → 2026-12-31 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `237a34a8a866` · [字段定义](../../DATASET.md)*
