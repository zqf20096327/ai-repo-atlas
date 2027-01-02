# sacroferno/llama-cpp-nodp4a-opt

⭐ 4 · Shell · MIT · 推送 2026-11-23 · [GitHub](https://github.com/sacroferno/llama-cpp-nodp4a-opt) · 个人维护

**面向无 dp4a 旧 GPU 的 llama.cpp CUDA 优化补丁集**

针对 llama.cpp（固定基线 commit）的 6 个顺序补丁：为 cc<6.1 的 NVIDIA GPU（Maxwell、Tesla M40/M60、P100）提供 Q4_K/Q5_K/Q6_K matvec 与 q8_0 decode FlashAttention CUDA kernel，另含 recurrent 算子融合、批量 GPU 采样、H2D 暂存批处理与 WDDM/WSL2 传输路径修复。通过脚本应用补丁后需以 CMake 从源码编译 llama.cpp，并用 verify.sh 验证输出与基准一致。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为无 __dp4a 的 GPU 提供寄存器反量化 matvec 与 decode FlashAttention kernel
- 批量 GPU 采样与 stream-gap ubatch 支持 32 槽并发服务
- WDDM/WSL2 下以流内核替代 cudaMemcpyAsync 降低传输延迟
- 补丁拆分为 6 个顺序文件，可逐个检查或 cherry-pick

## 适用场景

- 在 GTX 9xx / Tesla M40 等旧卡上运行 llama.cpp 并提升解码速度
- WSL2 环境下降低 host-device 传输延迟
- 需要多槽批量推理服务并复用 GPU 采样的部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Patch series for `ggml-org/llama.cpp` (base commit `149f5641b931aaf33697d70f9abc90c3e5300247`, release `b12098`, 3 N
> L10: This repository is frozen against commit `149f564`. Patches are split into 6 sequential files so individual changes
> L64: Set `CMAKE_CUDA_ARCHITECTURES` to your GPU compute capability (`52` for Maxwell GTX 9xx / Tesla M40/M60, `60` for T

## 星数曲线

```mermaid
xychart-beta
    title "sacroferno/llama-cpp-nodp4a-opt 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c6e2222cba12` · [字段定义](../../DATASET.md)*
