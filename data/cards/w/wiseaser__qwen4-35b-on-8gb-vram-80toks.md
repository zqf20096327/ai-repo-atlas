# wiseaser/qwen4-35b-on-8gb-vram-80toks

⭐ 622 · 推送 2026-12-08 · [GitHub](https://github.com/wiseaser/qwen4-35b-on-8gb-vram-80toks) · 个人维护 · 中文 README

**在 8GB 显存单卡上运行 Qwen4-35B MoE 的实测配置与数据**

记录在单张 RTX 3060 8GB + 32GB RAM 上，用 Strata 0.1.74 引擎运行 Qwen4-35B-A3B（UD-IQ4_XS GGUF）的完整配置：全部专家权重驻留主机内存、VRAM 只缓存工作集，配合 int8 K/V、MTP 草稿头（窗口 2）等参数。给出 prefill/decode 速率表、上下文分档策略（128K/600K/1M）、VRAM 峰值与测量方法。限制：数字来自专用推理服务器环境，不含其他负载；仅覆盖 Windows/CUDA 13 路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整可复现的 strata.exe 命令行与参数表（含占位符说明）
- prefill 最高 1483 tok/s、日常 decode 约 70 tok/s 的实测数据
- 128K–1M 上下文分档对应的 K/V 参数与内存开销实测
- 说明峰值 87.1 tok/s 来自 99% 草稿接受率的重复生成场景

## 适用场景

- 在 8GB 显存显卡上运行 35B MoE 模型
- 参考该配置调优本地推理的上下文长度与显存占用
- 对照测量方法复现或验证本地推理吞吐

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # Qwen4-35B-A3B on a single RTX 3060 8GB: 80 tok/s decode
> L21: |Engine|Strata 0.1.74 (`strata.exe`, CUDA 13 build)|
> L24: 8 GB of VRAM is the hard constraint: the weights do not fit, so all 256 experts stay in host

## 星数曲线

```mermaid
xychart-beta
    title "wiseaser/qwen4-35b-on-8gb-vram-80toks 星数(近 23 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 679
    line [43, 176, 320, 380, 409, 424, 441, 457, 466, 479, 488, 505, 517, 533, 546, 556, 569, 579, 592, 601, 609, 611, 622]
```

2026-12-07 43 → 2027-01-01 622（+579）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `82bddfd316d6` · [字段定义](../../DATASET.md)*
