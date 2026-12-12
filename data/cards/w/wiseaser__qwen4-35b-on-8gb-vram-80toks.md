# wiseaser/qwen4-35b-on-8gb-vram-80toks

⭐ 409 · 推送 2026-12-08 · [GitHub](https://github.com/wiseaser/qwen4-35b-on-8gb-vram-80toks) · 个人维护 · 中文 README

**在 8GB 显存显卡上运行 Qwen4-35B MoE 的实测配置与数据**

记录在单张 RTX 3060 8GB + 32GB 内存上，用 Strata 0.1.74 引擎运行 Qwen4-35B-A3B（UD-IQ4_XS GGUF）的完整配置与实测吞吐：日常解码约 70 tok/s，峰值 87.1 tok/s，prefill 1483 tok/s。关键机制：256 个专家权重全部驻留内存，仅工作集缓存到显存；K/V 按上下文分级驻留显存或锁定内存；MTP 投机解码窗口 2。给出参数表、命令行、上下文分级与测量方法，标注峰值数据为重复文本最佳情形。面向想在消费级硬件上本地运行大 MoE 模型的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8GB 显存运行 35B MoE：专家权重驻留内存、工作集缓存显存
- K/V 按上下文三级策略：显存按需 / 锁定内存（int8、k8v4）
- 完整参数表与命令行，含每项参数的取值原因
- 测量方法说明：专用推理服务器、独立进程、引擎 timings 输出

## 适用场景

- 在 8GB 显卡上复现运行 35B MoE 的参数配置
- 规划长上下文本地推理时选择上下文分级与 K/V 策略
- 参考消费级硬件上的解码与 prefill 吞吐数据

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L22: |Model|Qwen4-35B-A3B, UD-IQ4_XS (Unsloth GGUF)|
> L24: 8 GB of VRAM is the hard constraint: the weights do not fit, so all 256 experts stay in host
> L58: Day-to-day decode lands around 70 tok/s and stays there in real long-context tasks. The 87.1

## 星数曲线

```mermaid
xychart-beta
    title "wiseaser/qwen4-35b-on-8gb-vram-80toks 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 10 --> 413
    line [43, 176, 320, 380]
```

2026-12-07 43 → 2026-12-12 380（+337）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `032660ba5252` · [字段定义](../../DATASET.md)*
