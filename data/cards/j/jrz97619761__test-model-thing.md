# jrz97619761/test-model-thing

⭐ 431 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/jrz97619761/test-model-thing) · 个人维护

**基于 MLX 的语言模型架构实验与训练 CLI 框架**

TMT 是一个进行中的 MLX 框架与命令行工具，用于实验替代性语言模型架构与分布式/去中心化训练。已内置 RTU 启发的 RNN 块（替代 BPTT）、可插拔层/损失函数框架、BPE 分词、CoLA 与 bit-per-byte 基准，CLI 支持训练、基准测试及多尺寸/多块组合扫描。当前仅支持 Apple Silicon macOS 与 CUDA GPU/CPU 的 Linux/WSL，Linux 安装文档尚在编写，作者自述处于非常早期阶段、大量功能仅在路线图中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- CLI 支持训练、基准测试与多尺寸/多块组合扫描
- RTU 启发的 RNN 块替代 BPTT 的概念验证
- 层/块/损失函数可直接插入默认编码器与解码器
- 承诺训练代码与数据永久宽松开源（MIT）

## 适用场景

- 在 Apple Silicon 上训练和对比小型语言模型架构
- 扫描不同模型尺寸与块组合做实验对比
- 在 CoLA 和 bit-per-byte 基准上评测自研架构

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: TMT is a work-in-progress MLX-based framework and command-line tool for experimenting with alternative language mod
> L15: TMT runs on macOS (any Apple Silicon) and Linux and WSL (any CUDA-supported GPU, or CPU). AMD support is not availa

## 星数曲线

```mermaid
xychart-beta
    title "jrz97619761/test-model-thing 星数(近 14 点)"
    x-axis ["2026-11-08", "2026-11-15", "2026-11-22", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 317 --> 440
    line [327, 328, 329, 330, 331, 330, 337, 358, 400, 410, 420, 426, 430, 430]
```

2026-11-08 327 → 2026-12-08 430（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1dd8206ea627` · [字段定义](../../DATASET.md)*
