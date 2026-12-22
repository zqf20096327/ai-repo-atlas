# baobao1044/VMem

⭐ 5 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/baobao1044/VMem) · 个人维护

**为 LLM 推理提供压缩内存/双 GPU VRAM/SSD 分层虚拟内存的 Rust 库**

以 27 个纯 std Rust crate 实现的五层内存层次结构库：数据保持压缩态经总线传输，仅在 CPU AVX2 寄存器或 GPU 寄存器内解包计算，冷数据按 2 MiB 超块写入 SSD；含 HyperVRAM 双 GPU 上下文扩展与 FlashStream 零磨损 SSD 层。附带 CUDA/OpenCL 内核与 vmem-ai crate 用于 LLM 推理与精确注意力计算，提供 CI 与云端基准工作流。面向系统研究与 LLM 推理场景，采用非商业免费+付费商业的双许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免解压 SIMD 计算：数据压缩态过总线，仅在 CPU/GPU 寄存器内解包
- HyperVRAM 双 GPU 扩展与 FlashStream 零磨损 SSD 分层（2 MiB 超块）
- 纯 Rust 27 crate、0 个外部 crates.io 依赖，支持 OpenCL 与 CUDA PTX
- 提供 CI 与 GitHub 云端基准工作流及审计对照表（含自身劣势场景说明）

## 适用场景

- 在有限 VRAM/RAM 的 GPU 上运行大参数量 LLM 推理
- 替代传统解压式压缩存储做数据分析与向量检索
- 研究免解压计算与内存层次结构的系统实现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L21:  Pure Rust 27 Crates 0 Dependencies
> L32: **Version / Phiên bản:** **`v5.5.0` (`main`: `v5.5.2` + `Resonant-ColSlab v7`)** — **27 Pure-`std` & `#![no_std]` R

## 星数曲线

```mermaid
xychart-beta
    title "baobao1044/VMem 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-18 4 → 2026-12-22 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `fdf10faf9e3c` · [字段定义](../../DATASET.md)*
