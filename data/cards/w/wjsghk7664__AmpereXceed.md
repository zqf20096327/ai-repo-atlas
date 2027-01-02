# wjsghk7664/AmpereXceed

⭐ 18 · Cuda · MIT · 推送 2027-01-01 · [GitHub](https://github.com/wjsghk7664/AmpereXceed) · [官网](https://wjsghk7664.github.io/CUDAXceed/) · 个人维护

**面向 NVIDIA Ampere GPU 的 C++/CUDA LLM 推理引擎**

从上游 CUDAXceed v1.0.0 确定性导出的 Ampere（sm_80/sm_86）专用分支，通过 CMake 从源码编译，产出 vx、vx-serve 等可执行文件，提供预填充、解码、推测解码与多用户服务，支持 FITQ/VTQ/GGUF 量化格式与 30+ GGUF 模型，并附 OpenAI API 兼容标签。README 列出 RTX 3060/3090 与 A100 上的基准数据，模型权重以 Hugging Face karwin7664 账号下的 131 个量化检查点分发。MIT 许可，需 CUDA 12.8+ 工具链。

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

- 专为 Ampere sm_80/sm_86（A100、RTX 30 系列、CMP 170HX）编译优化
- 支持 FITQ 1.0、FITQ-128、VTQ 1.0 与 30+ GGUF 量化格式
- 提供 DFlash2/DMTP 推测解码与多用户并发服务（vx-serve）
- 配套 131 个 Hugging Face 预量化检查点

## 适用场景

- 在 A100 或 RTX 30 系列 GPU 上本地运行 MoE 与 Dense 模型推理
- 以 OpenAI API 兼容方式部署推理服务
- 使用 FITQ/VTQ 量化格式降低大模型显存占用

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L13: Specialized derivative repository deterministically exported from upstream **CUDAXceed v1.0.0** (`CX_ARCH_PACKS=amp
> L29: |**Target Architecture**|**Ampere (`sm_80 / sm_86`)** — A100 SXM4/PCIe (40GB/80GB), CMP 170HX, RTX 3090/3080/3060, 
> L32: |**Emitted Binaries**|`vx`, `vx-serve`, `vx-prefill`, `vx-spec`, `vx-tier`|

## 星数曲线

```mermaid
xychart-beta
    title "wjsghk7664/AmpereXceed 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 10 --> 19
    line [11, 13, 14, 16, 18, 18]
```

2026-12-23 11 → 2027-01-02 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3d34eecb3426` · [字段定义](../../DATASET.md)*
