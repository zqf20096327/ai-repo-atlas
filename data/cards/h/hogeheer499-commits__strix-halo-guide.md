# hogeheer499-commits/strix-halo-guide

⭐ 376 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/hogeheer499-commits/strix-halo-guide) · [官网](https://strixhaloguide.com/) · 个人维护

**AMD Strix Halo 本地大模型搭建指南与基准数据集**

面向 AMD Ryzen AI MAX+ 395（Strix Halo）硬件的本地 LLM 搭建指南与基准数据集：提供 128GB 内存机型的 Ubuntu 24.04 安装脚本（GRUB 参数、Mesa/RADV 升级、Ollama Vulkan 配置）、启动与答案自检脚本，并汇总单机与 13 台社区系统的 llama-bench 实测数据。脚本限定 128GB 级 Ubuntu 24.04 系统运行，无自动回滚，全量硬件验证尚未完成。指南代码 MIT、文本与数据 CC BY 4.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键 setup.sh 配置 Vulkan/RADV + Ollama 本地推理环境
- 附 boot/answer 自检脚本验证模型是否 100% GPU 运行
- 收录 13 台 Strix Halo 系统的跨 OEM 实测基准与原始日志
- 维护者向上游 13 个开源项目合并了 19 个 PR

## 适用场景

- 在 Strix Halo 小主机上按步骤跑通本地大模型
- 购机前按 RAM 大小与任务选择合适型号与配置
- 复现或提交跨 OEM 的性能基准数据

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # Strix Halo Guide: AMD Ryzen AI MAX+ 395 Local LLM Setup & Benchmarks
> L12: This guide gives you one setup script and measurements from one 128GB Beelink GTR9 Pro. Community results are kept 
> L32: Run a local LLM on the GPU of a 128GB AMD Strix Halo / Ryzen AI MAX+ 395 (Radeon 8060S) with Ubuntu 24.04, Ollama a

## 星数曲线

```mermaid
xychart-beta
    title "hogeheer499-commits/strix-halo-guide 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 362 --> 377
    line [363, 370, 372, 373, 372, 373, 374, 373, 374, 375, 376, 376]
```

2026-11-07 363 → 2026-12-07 376（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4b6b7897aa61` · [字段定义](../../DATASET.md)*
