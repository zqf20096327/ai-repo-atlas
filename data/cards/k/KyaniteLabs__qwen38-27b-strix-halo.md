# KyaniteLabs/qwen38-27b-strix-halo

⭐ 15 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/KyaniteLabs/qwen38-27b-strix-halo) · [官网](https://kyanitelabs.tech/blog/qwen-27b-strix-halo-complete) · 个人维护

**AMD Strix Halo 上运行 Qwen3.8-27B 的调优服务配置与测量记录**

面向 AMD Strix Halo（Ryzen AI Max+ 395）的 llama.cpp 服务配置仓库：提供权重量化、KV cache 4-bit、262k 上下文、MTP+ngram 投机解码等冻结参数，附启动脚本、ROCm/HIP 环境文件、agent 前缀文档及基准测试套件（吞吐、GSM8K、needle 检索、time-per-task 电池）。README 以预注册门槛记录各配置的测量过程与负面结果，标注测量口径修正。限定于该 APU 硬件与该模型，需要自备 GGUF 权重与 llama.cpp b10435+ 运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冻结的最优服务配置：UD-Q4_K_XL、262,144 上下文、K+V q4_0 KV cache
- MTP + ngram-mod 投机解码的完整 flag 组合与参数扫描记录
- 262k 窗口下 needle 精确检索与视觉修复的验证记录
- bench 套件与 time-per-task 测量工具随仓库提供

## 适用场景

- 在 Strix Halo APU 上按给定配置本地部署 Qwen3.8-27B
- 复现或扩展该硬件上的推理吞吐与检索质量测试
- 参考投机解码与 KV 量化参数的 A/B 实验方法

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L1: # Qwen3.8-27B on Strix Halo — tuned serving profile
> L11: on **AMD Strix Halo** (Ryzen AI Max+ 395, Radeon 8060S, unified LPDDR5X, GTT 64GB) with
> L145: 2. Serve with `components/qwen38-27b-halo-mtp.ini` flags on llama.cpp **b10435+**:

## 星数曲线

```mermaid
xychart-beta
    title "KyaniteLabs/qwen38-27b-strix-halo 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-30"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-01 14 → 2026-12-30 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8c49e53b62bb` · [字段定义](../../DATASET.md)*
