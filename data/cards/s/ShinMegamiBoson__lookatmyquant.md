# ShinMegamiBoson/lookatmyquant

⭐ 1,248 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/ShinMegamiBoson/lookatmyquant) · [官网](https://lookatmyquant.com) · 个人维护

**量化编译器与 MLX/CUDA/Swift 运行时：把大模型压进预算**

提供按 KL 散度逐块分配低位码的量化编译器，并附带 Apple Silicon（MLX）、NVIDIA CUDA 与 iOS/macOS（Swift）运行时；README 列出 Qwen4-35B-A3B 与 Inkling-2-Mini 两个已发布模型的多个量化档位、磁盘流式移动端分片、投机解码 MTP 头与四档视觉编码器，附基准表格。代码为 MIT 许可，检查点发布在 Hugging Face，论文与方法说明在外部站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 KL 散度的逐块量化码分配编译器（含三阶段字节分配器）
- 支持 MLX、CUDA、Swift 三平台运行时与磁盘流式移动端分片
- 原生 MTP 投机解码头与四档压缩视觉编码器（2.5bpw–bf16）
- 检查点发布于 Hugging Face，代码 MIT 许可

## 适用场景

- 把大模型量化到指定内存预算后在 Apple Silicon 上本地推理
- 在 H100 等数据中心 GPU 上运行低位量化检查点
- 为移动端准备磁盘流式分片模型与投机解码加速

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: LookAtMyQuant is a quantization compiler and multi-platform runtime for Apple Silicon (MLX), NVIDIA GPUs (CUDA), and
> L5: The papers, methods, and full results live at lookatmyquant.com: LookAtMyQuant compiler, LookAtMyQuant 2, Encycloped

## 星数曲线

```mermaid
xychart-beta
    title "ShinMegamiBoson/lookatmyquant 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 734 --> 1294
    line [780, 803, 813, 837, 970, 1060, 1099, 1152, 1248]
```

2026-12-06 780 → 2026-12-16 1,248（+468）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `9821afebaebb` · [字段定义](../../DATASET.md)*
