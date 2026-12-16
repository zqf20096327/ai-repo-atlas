# hogeheer499-commits/strix-halo-guide

⭐ 382 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/hogeheer499-commits/strix-halo-guide) · [官网](https://strixhaloguide.com/) · 个人维护

**面向 Strix Halo 硬件用户的本地 LLM 部署指南与基准集**

针对 AMD Strix Halo（Ryzen AI MAX+ 395）平台的本地大模型部署指南：提供一键安装脚本、128GB 内存专用启动参数、Qwen4 向导脚本，并附 GPU（Vulkan/RADV）与 NPU 两条运行路径的实测吞吐数据、MTP 投机解码调优、Ollama 与 llama.cpp 配置配方。数据来自一台 128GB Beelink GTR9 Pro 及 13 个社区系统，含原始日志。脚本仅限 Ubuntu 24.04 且约 128GB 内存机型，无自动回滚。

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

- Qwen4 一键向导脚本（git clone + python3 运行）
- GPU（Vulkan/RADV）与 NPU 两条运行路径的实测吞吐数据
- Ollama 3 行调优配方（92.2 tok/s）与 MTP 投机解码设置
- 含原始日志与 13 个社区系统交叉验证结果

## 适用场景

- 在 Strix Halo 迷你主机上部署并调优本地 Qwen4 模型
- 对比不同后端（Ollama/llama.cpp）与量化的推理速度
- 购买前按 RAM 容量选择合适的 Strix Halo 系统

## 场景标签

`模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L1: # Strix Halo Guide: AMD Ryzen AI MAX+ 395 Local LLM Setup & Benchmarks
> L71: Run a local LLM on the GPU of a 128GB AMD Strix Halo / Ryzen AI MAX+ 395 (Radeon 8060S) with Ubuntu 24.04, Ollama a
> L157: ## Community-Tested Rules Of Thumb

## 星数曲线

```mermaid
xychart-beta
    title "hogeheer499-commits/strix-halo-guide 星数(近 11 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 371 --> 383
    line [372, 373, 374, 373, 374, 375, 376, 379, 381, 382, 382]
```

2026-11-17 372 → 2026-12-16 382（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c11a24a96f7b` · [字段定义](../../DATASET.md)*
