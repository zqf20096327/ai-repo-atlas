# kr4ckhe4d/local-llm-benchmarks

⭐ 22 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/kr4ckhe4d/local-llm-benchmarks) · [官网](https://covfefe.au/) · 个人维护

**AMD RDNA4 GPU 上本地 LLM 的 llama.cpp 实测基准数据集**

记录在 RX 9070 XT 与 Radeon AI PRO R9700（RDNA4/gfx1201）上以 llama.cpp/ROCm 运行本地模型的实测数据：吞吐、显存占用、GGUF 量化质量（对 BF16 的 KL 散度）、MTP/DFLash2 投机解码、128K+ 长上下文表现，以及将 Claude Code、aider、Cline、Pi 等编码 agent 接到本地模型上的可用性测试。全部数据来自作者的机器，脚本与原始日志存于 benchmarks/，配套网站提供图表化结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GGUF 各量化档位的 KL 散度质量评估（对 BF16）
- MTP/DFLash2 投机解码与 MoE 双卡（免 CPU 专家卸载）加速实测
- Claude Code/aider/Cline/Pi 接本地模型的实测记录与 loop 模板
- 256K 窗口预设与 ~246K 提示的 needle recall 测试

## 适用场景

- 选购 RDNA4 显卡跑本地 LLM 前查看实测吞吐与显存数据
- 为本地模型选择量化档位时参考 KLD 质量数据
- 了解编码 agent（Claude Code 等）跑本地模型的可行性与问题

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L1: # llama.cpp on AMD Radeon RDNA4 with ROCm: measured local LLM benchmarks
> L8: local models. Every figure here was measured on this machine; scripts and raw
> L9: logs are in `benchmarks/`.

## 星数曲线

```mermaid
xychart-beta
    title "kr4ckhe4d/local-llm-benchmarks 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-12-06", "2026-12-14", "2026-12-22"]
    y-axis "stars" 17 --> 23
    line [18, 19, 21, 22, 22]
```

2026-11-23 18 → 2026-12-22 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2d4df86aca79` · [字段定义](../../DATASET.md)*
