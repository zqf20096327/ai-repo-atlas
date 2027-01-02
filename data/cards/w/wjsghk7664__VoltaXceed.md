# wjsghk7664/VoltaXceed

⭐ 30 · Cuda · MIT · 推送 2026-12-31 · [GitHub](https://github.com/wjsghk7664/VoltaXceed) · [官网](https://wjsghk7664.github.io/CUDAXceed/) · 个人维护

**面向 NVIDIA Volta (sm_70) GPU 的三层卸载 LLM 推理引擎**

从上游 CUDAXceed v1.1.0 导出的专用分支仓库，针对 Tesla V100 与 Titan V（sm_70）提供 C++20/CUDA 实现的 LLM 推理引擎，采用 VRAM/RAM/NVMe 三层卸载结构与无损投机解码（DFly2.1/DSpark/DFlash-2/MTP）。提供 vx、vx-serve、vx-prefill、vx-spec、vx-tier 二进制，通过 HTTP 提供 OpenAI/Anthropic/Responses/Ollama 格式接口，配套 karwin7664 账号下 144 个预量化 Hugging Face 检查点。README 载有 V100 单卡与 6 卡配置的物理基准表；许可证为 MIT，构建需 CUDA 12.8/12.9 工具链与 CMake/Ninja 编译。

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

- 三层 VRAM↔RAM↔NVMe 零交换多卡卸载
- 无损投机解码：DFly2.1 / DSpark / DFlash-2 / Native MTP
- OpenAI / Anthropic / Responses / Ollama HTTP 服务接口
- 144 个兼容 Hugging Face 预量化检查点（karwin7664）

## 适用场景

- 在 Tesla V100 / Titan V 上运行 MoE 与 Dense 模型推理
- 在显存不足以容纳整模时通过 RAM/NVMe 卸载运行大参数模型
- 通过 OpenAI 兼容 HTTP 接口向多用户提供推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: Specialized derivative repository deterministically exported from upstream **CUDAXceed v1.1.0** (`CX_ARCH_PACKS=vol
> L22: - **3-Tier `VRAM ↔ RAM ↔ NVMe` & Lossless Speculative Decoding**: Zero-swap multi-GPU offload, `DFly2.1` / `DSpark`
> L32: |**Emitted Binaries**|`vx`, `vx-serve`, `vx-prefill`, `vx-spec`, `vx-tier`|

## 星数曲线

```mermaid
xychart-beta
    title "wjsghk7664/VoltaXceed 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 32
    line [10, 14, 18, 20, 27, 30, 30]
```

2026-12-21 10 → 2027-01-02 30（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `11010778bc9d` · [字段定义](../../DATASET.md)*
