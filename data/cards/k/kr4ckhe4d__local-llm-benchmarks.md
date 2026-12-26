# kr4ckhe4d/local-llm-benchmarks

⭐ 22 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/kr4ckhe4d/local-llm-benchmarks) · [官网](https://covfefe.au/) · 个人维护

**AMD RDNA4 GPU 上 llama.cpp 本地模型实测基准集**

记录在 RX 9070 XT 与 Radeon AI PRO R9700 双卡、ROCm 环境下的本地 LLM 实测数据：吞吐、显存占用、GGUF 量化质量（对 BF16 的 KL 散度）、MTP 投机解码、128K+ 长上下文保持率，以及将 Claude Code/aider/Cline 等编码 agent 接到本地模型的运行记录。所有数据来自同一台机器，脚本与原始日志存于 benchmarks/ 目录，配套网站以图表形式展示同一结果。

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

- 双 RDNA4 卡（合计 48.9 GB VRAM）上逐模型实测吞吐与长上下文衰减数据
- GGUF 各量化档的 KLD 质量评估与投机解码（MTP/DFlash2）加速对比
- llama-server 路由同时服务 llama.cpp 与 Radiance 两类引擎的预设配置
- Claude Code/aider/Cline 对接本地模型的实测写文与无人值守循环模板

## 适用场景

- 选购 AMD 显卡跑本地 LLM 前查阅实测吞吐与显存数据
- 为本地模型选择合适的 GGUF 量化档并评估质量损失
- 参考如何把 Claude Code 等 agent 接到本地模型上运行

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L1: # llama.cpp on AMD Radeon RDNA4 with ROCm: measured local LLM benchmarks
> L8: local models. Every figure here was measured on this machine; scripts and raw

## 星数曲线

```mermaid
xychart-beta
    title "kr4ckhe4d/local-llm-benchmarks 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-06", "2026-12-14", "2026-12-26"]
    y-axis "stars" 17 --> 23
    line [18, 19, 21, 22, 22]
```

2026-11-27 18 → 2026-12-26 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `392436966f16` · [字段定义](../../DATASET.md)*
