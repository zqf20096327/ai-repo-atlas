# kr4ckhe4d/local-llm-benchmarks

⭐ 22 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/kr4ckhe4d/local-llm-benchmarks) · [官网](https://covfefe.au/) · 个人维护

**AMD RDNA4 GPU 上 llama.cpp 本地大模型的实测基准数据集**

收录在一套固定硬件（RX 9070 XT + Radeon AI PRO R9700、ROCm、Linux）上对 llama.cpp 与 Radiance 引擎的本地 LLM 实测结果：吞吐、显存占用、GGUF 量化质量（KLD）、MTP/投机解码、128K-256K 长上下文，以及让 Claude Code/aider/Cline/Pi 等编码代理接入本地模型的配置与问题记录。全部数字来自作者实机测量，脚本与原始日志放在 benchmarks/ 目录，另提供同名网站以图表和可检索文章呈现，适合需要在 AMD 消费级显卡上跑本地模型并接编码代理的开发者查阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RDNA4 双卡实测吞吐、显存与 128K/256K 深度衰减数据
- GGUF 量化质量以对 BF16 的 KLD 散度度量
- MTP/DFlash2 投机解码与 CPU expert offload 对比数据
- Claude Code/aider/Cline/Pi 接本地模型的配置脚本与问题记录

## 适用场景

- 在 AMD RDNA4 显卡上选型本地模型的量化等级与上下文长度
- 为编码代理配置 llama.cpp 本地模型时参考已知问题与修复
- 评估 MoE 模型双卡部署与 CPU offload 的收益

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: local models. Every figure here was measured on this machine; scripts and raw
> L9: logs are in `benchmarks/`.
> L88: |File|What it answers|

## 星数曲线

```mermaid
xychart-beta
    title "kr4ckhe4d/local-llm-benchmarks 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-06", "2026-12-14", "2026-12-21"]
    y-axis "stars" 17 --> 23
    line [18, 19, 21, 22, 22]
```

2026-11-22 18 → 2026-12-21 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `37a023342071` · [字段定义](../../DATASET.md)*
