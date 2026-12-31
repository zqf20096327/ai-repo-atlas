# yushkevichv/qwen4-mac-tuning

⭐ 8 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yushkevichv/qwen4-mac-tuning) · 个人维护

**Apple Silicon Mac 上运行 Qwen4-35B-A3B 的构建选型与引擎基准指南**

一份面向 Apple Silicon Mac 用户的本地运行实用指南：汇总多个 Qwen4-35B-A3B 自定义构建（Stock、ISTA、oQ3h、CreeJee、Swift 等）在 64K 上下文下的 Prefill/Decode 速度与内存占用，并对比 6 个推理引擎（Splash、uzu、oMLX、Strata、llama.cpp、Ollama）按 Mac 内存给出推荐组合。仓库提供启动命令文件 run_recipes.sh/txt、基准汇总表、社区基准收集与版本历史。所有基准为 M5 Pro 48GB 单机单次运行（N=1）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 Qwen4 构建的 64K 上下文速度/内存对比表（Apache-2.0 许可）
- 6 个推理引擎基准：Splash、uzu、oMLX、Strata、llama.cpp、Ollama
- 按 Mac 内存（16–48GB+）的推荐配置速查表
- run_recipes 启动命令、社区基准（25+ 读者环境）与基准汇总表

## 适用场景

- 我要在 24/32/48GB 的 Mac 上选一个合适的 Qwen4 量化构建
- 我想对比 Splash、uzu、llama.cpp、Ollama 在 Apple Silicon 上的速度和内存
- 我想提交自己的 Mac/GPU 基准结果到社区表格

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7: A practical guide to running `Qwen4-35B-A3B` locally on Apple Silicon (`MacBook Pro M5 Pro, 48 GB`): which build to 
> L24: *¹ `ISTA IQ3_XXS` (`14.5 GB`) was paired with the same cached `10.7 GB` PLE table used by the other builds for equa

## 星数曲线

```mermaid
xychart-beta
    title "yushkevichv/qwen4-mac-tuning 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-27", "2026-12-31"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-24 7 → 2026-12-31 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `286ad8411b29` · [字段定义](../../DATASET.md)*
