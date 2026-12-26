# hogeheer499-commits/strix-halo-guide

⭐ 390 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/hogeheer499-commits/strix-halo-guide) · [官网](https://strixhaloguide.com/) · 个人维护

**AMD Strix Halo 本地 LLM 实测指南与配置脚本**

面向 Ryzen AI MAX+ 395（Strix Halo）设备的本地大模型运行指南：提供 6 步 Quick Start、自动配置脚本（设置 GRUB 启动参数、Mesa/RADV、Ollama Vulkan 环境变量）、GPU 与 NPU 两条运行路径、MTP 投机解码调优参数，以及 128GB Beelink GTR9 Pro 上的 llama-bench 实测数据与 13 个社区系统的结果汇总。代码 MIT、文本数据 CC BY 4.0 双许可发布。脚本仅支持 Ubuntu 24.04 且限 120–136GiB 内存，无自动回滚。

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

- 含自动配置脚本与启动/答案自检脚本（PASS 校验）
- GPU (Vulkan/RADV) 与 NPU 双路径实测数据，附原始日志
- Ollama 3 行调优配方（MTP 2）：92.2 tok/s 代码测试
- 汇总 13 个 Strix Halo 系统的社区实测结果

## 适用场景

- 在 128GB Strix Halo 机器上跑通本地 Qwen 模型
- 为不同内存容量选择模型与运行参数
- 购前对比各 OEM Strix Halo 主机的实测表现

## 场景标签

`模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L1: # Strix Halo Guide: AMD Ryzen AI MAX+ 395 Local LLM Setup & Benchmarks
> L33: **All tested settings and charts:** Qwen4 on Strix Halo · technical guide
> L60: This guide gives you one setup script and measurements from one 128GB Beelink GTR9 Pro. Community results are kept 

## 星数曲线

```mermaid
xychart-beta
    title "hogeheer499-commits/strix-halo-guide 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 373 --> 391
    line [374, 375, 376, 379, 381, 382, 384, 386, 388, 390, 390]
```

2026-11-27 374 → 2026-12-26 390（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `090aaec5e5e4` · [字段定义](../../DATASET.md)*
