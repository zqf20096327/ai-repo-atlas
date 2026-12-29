# StarryFirefly-Armillary/Qwen4-35B-A3B-5070Laptop

⭐ 12 · Python · 推送 2026-12-25 · [GitHub](https://github.com/StarryFirefly-Armillary/Qwen4-35B-A3B-5070Laptop) · 个人维护 · 中文 README

**在 8GB 显存笔记本上跑通 Qwen4-35B-A3B 的部署记录与调参指南**

记录在 RTX 5070 Laptop（8 GB 显存、Blackwell sm_120、无 AVX-512 CPU）上运行 Qwen4-35B-A3B（35B MoE、激活 3B）的完整过程：使用 Strata 引擎 0.1.77 官方包（免编译）+ DFlash2 草稿加速 + CPU 视觉读图，提供 32K 到 512K 五档上下文参数表、部署脚本与 WSL2 内存配置，AGENTS.md 记录每项参数的实测依据与已否决方案。面向想在低显存硬件上本地运行大模型的用户，依赖参考仓库的补丁与热度表，模型权重需自行下载（约 30.6 GiB）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五档上下文参数表（32K/64K/128K/262K/512K）及各档实测吞吐
- DFlash2 草稿加速（242 MiB 显存，接受率 66–82%）
- CPU 视觉读图不占显存，OpenAI/Anthropic 兼容接口
- AGENTS.md 记录 28 条踩坑与已否决的参数方案

## 适用场景

- 在 8GB 显存笔记本上复现 35B MoE 本地推理
- 参考五档参数在自己的硬件上调整 KV 与专家缓存配置
- 排查 WSL2 + CUDA 环境下的 OOM 与性能波动问题

## 场景标签

 · 领域:LLM 本地推理部署

## 证据(README 行号)

> L1: # Qwen4-35B-A3B on RTX 5070 Laptop (8 GB VRAM)
> L8: 本仓库记录的是在**另一套硬件**（Blackwell sm_120 + 无 AVX-512 的 CPU）上重新走通的过程与实测差异。
> L11: > 这份 README 只讲结论和操作。

## 星数曲线

```mermaid
xychart-beta
    title "StarryFirefly-Armillary/Qwen4-35B-A3B-5070Laptop 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-29"]
    y-axis "stars" 2 --> 13
    line [3, 4, 6, 7, 8, 9, 11, 12, 12]
```

2026-12-10 3 → 2026-12-29 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `87c8a033d5d4` · [字段定义](../../DATASET.md)*
