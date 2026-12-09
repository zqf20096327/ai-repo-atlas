# hogeheer499-commits/strix-halo-guide

⭐ 376 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/hogeheer499-commits/strix-halo-guide) · [官网](https://strixhaloguide.com/) · 个人维护

**AMD Strix Halo 本地大模型部署教程与实测基准**

面向 AMD Ryzen AI MAX+ 395（Strix Halo）设备所有者的部署指南仓库：提供 128GB 内存机型上以 Ubuntu 24.04 + Ollama + Vulkan/RADV 运行 Qwen 系列模型的安装脚本、启动向导、自检脚本，并附一台 Beelink GTR9 Pro 与 13 台社区设备的 llama-bench 吞吐实测数据。指南代码为 MIT 许可，文本与数据为 CC BY 4.0；脚本仅限 128GB 机型 Ubuntu 24.04，无自动回滚。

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

- 一键设置脚本配置内核参数、Mesa/RADV 与 Ollama Vulkan 环境变量
- Qwen4 启动向导（Python 脚本）检查环境并引导下载与启动
- 包含单机 55 项测试与 13 台社区设备的吞吐量实测及原始日志
- boot/answer 自检脚本验证 GPU 运行状态

## 适用场景

- 在 Strix Halo 迷你主机上从零配置本地 LLM 运行环境
- 选购前查阅不同内存容量机型的实测吞吐数据
- 按内存大小挑选可运行的模型与量化档位

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # Strix Halo Guide: AMD Ryzen AI MAX+ 395 Local LLM Setup & Benchmarks
> L54: This guide gives you one setup script and measurements from one 128GB Beelink GTR9 Pro. Community results are kept 
> L63: ## Quick Start (6 Steps)

## 星数曲线

```mermaid
xychart-beta
    title "hogeheer499-commits/strix-halo-guide 星数(近 10 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-16", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-06", "2026-12-09"]
    y-axis "stars" 371 --> 377
    line [372, 373, 372, 373, 374, 373, 374, 375, 376, 376]
```

2026-11-10 372 → 2026-12-09 376（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `665b02cb2eea` · [字段定义](../../DATASET.md)*
