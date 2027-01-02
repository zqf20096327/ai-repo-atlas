# hogeheer499-commits/strix-halo-guide

⭐ 394 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/hogeheer499-commits/strix-halo-guide) · [官网](https://strixhaloguide.com/) · 个人维护

**AMD Strix Halo 本地 LLM 部署教程：脚本+实测基准**

面向 AMD Strix Halo（Ryzen AI MAX+ 395）设备的本地 LLM 搭建指南：提供 Ubuntu 24.04 下的安装脚本（配置 GRUB 启动参数、Mesa/RADV、Ollama Vulkan 环境变量）、Qwen4 启动向导、启动/回答自检脚本，并附单台 128GB Beelink GTR9 Pro 的 Vulkan 与 NPU 实测数据、13 台社区系统的结果汇总。脚本仅限 128GB 级系统，无自动回滚；Ollama 版本被固定为 0.40.16 且整机新装未经完整验证。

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

- 一键 setup.sh 配置 GTT 参数、Mesa PPA 与 Ollama Vulkan 环境变量
- Qwen4 启动向导与 boot/answer 自检脚本（PASS 判定、GPU 占用确认）
- Qwen4-35B-A3B 的 GPU 与 NPU 实测吞吐数据及 MTP 投机解码设置
- 13 台社区系统结果与原始日志存档

## 适用场景

- 在 Strix Halo 机器上按步骤跑通 Ollama + Vulkan 的本地大模型
- 比较不同量化文件和设置下的推理吞吐
- 选购 Strix Halo 设备前查阅社区实测数据

## 场景标签

`教程课程` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # Strix Halo Guide: AMD Ryzen AI MAX+ 395 Local LLM Setup & Benchmarks
> L73: Run a local LLM on the GPU of a 128GB AMD Strix Halo / Ryzen AI MAX+ 395 (Radeon 8060S) with Ubuntu 24.04, Ollama a

## 星数曲线

```mermaid
xychart-beta
    title "hogeheer499-commits/strix-halo-guide 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 374 --> 395
    line [375, 376, 379, 381, 382, 384, 386, 388, 390, 391, 394, 394]
```

2026-12-03 375 → 2027-01-02 394（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4be4b9f28384` · [字段定义](../../DATASET.md)*
