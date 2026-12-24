# hogeheer499-commits/strix-halo-guide

⭐ 390 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/hogeheer499-commits/strix-halo-guide) · [官网](https://strixhaloguide.com/) · 个人维护

**AMD Strix Halo 机型本地跑 LLM 的实测教程与脚本集**

面向 AMD Ryzen AI MAX+ 395（Strix Halo）单机的本地 LLM 部署指南：提供 setup.sh 与 Python 向导脚本，完成内核启动参数、Mesa/RADV 升级与 Ollama Vulkan 配置，并附 GPU 与 NPU 两条运行路径、MTP 投机解码设置、llama-bench 基准表、13 台社区设备数据与原始日志。仅限 128GB 级 Ubuntu 24.04，脚本无自动回滚，需先阅读再执行。代码 MIT、文本数据 CC BY 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 setup.sh 完成 GRUB、Mesa RADV 与 Ollama Vulkan 配置
- Qwen4 在 Radeon GPU 与 NPU 两条运行路径的实测数据
- Ollama 与 llama.cpp 的调优配方及 llama-bench 原始日志
- 13 台 Strix Halo 系统的社区实测结果汇总

## 适用场景

- 在 Strix Halo 迷你主机上从零搭好本地 LLM 并验证 GPU 占用
- 为 128GB 统一内存机型挑选合适的 GGUF 量化模型
- 购买前对比不同 OEM 的 Strix Halo 实测成绩

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # Strix Halo Guide: AMD Ryzen AI MAX+ 395 Local LLM Setup & Benchmarks
> L71: Run a local LLM on the GPU of a 128GB AMD Strix Halo / Ryzen AI MAX+ 395 (Radeon 8060S) with Ubuntu 24.04, Ollama a
> L157: ## Community-Tested Rules Of Thumb

## 星数曲线

```mermaid
xychart-beta
    title "hogeheer499-commits/strix-halo-guide 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 372 --> 391
    line [374, 373, 374, 375, 376, 379, 381, 382, 384, 386, 388, 390]
```

2026-11-25 374 → 2026-12-24 390（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `63b8c4fce0b7` · [字段定义](../../DATASET.md)*
