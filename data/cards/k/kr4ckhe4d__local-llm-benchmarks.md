# kr4ckhe4d/local-llm-benchmarks

⭐ 23 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kr4ckhe4d/local-llm-benchmarks) · [官网](https://covfefe.au/) · 个人维护

**AMD RDNA4 GPU 上 llama.cpp 本地大模型实测基准数据集**

记录作者在 RX 9070 XT 与 Radeon AI PRO R9700（RDNA4/gfx1201）双卡、Linux + ROCm 环境下对 llama.cpp 与 Radiance 运行时的实测数据：吞吐量、VRAM 占用、GGUF 量化质量（KLD 对比 BF16）、MTP/DFlash2 投机解码、128K-256K 长上下文衰减，以及 Claude Code、aider、Cline、Pi 等编码 agent 接本地模型的运行结果。脚本与原始日志存于 benchmarks/ 目录，另有同名网站以图表展示并链接原始日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双卡 RDNA4（48.9 GB VRAM）环境下的实测吞吐与 prefill 数据
- GGUF 量化质量用 KL divergence 对比 BF16 度量
- MTP/DFlash2 投机解码与 MoE 双卡分配的实测结果
- Claude Code/aider/Cline/Pi 接本地模型的 agent 评测任务记录

## 适用场景

- 查询特定 AMD GPU 上特定量化模型的解码速度与显存占用
- 评估 GGUF 量化等级对模型质量的影响
- 了解编码 agent 配本地模型时的表现与常见问题

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # llama.cpp on AMD Radeon RDNA4 with ROCm: measured local LLM benchmarks
> L5: ROCm 7.2 under Linux. Throughput, VRAM fit, GGUF quantization quality (KL
> L8: local models. Every figure here was measured on this machine; scripts and raw

## 星数曲线

```mermaid
xychart-beta
    title "kr4ckhe4d/local-llm-benchmarks 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-14", "2026-12-27", "2027-01-02"]
    y-axis "stars" 18 --> 24
    line [19, 21, 22, 23, 23]
```

2026-12-03 19 → 2027-01-02 23（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7cb0cb6bb388` · [字段定义](../../DATASET.md)*
