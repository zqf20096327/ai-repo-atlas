# hogeheer499-commits/strix-halo-guide

⭐ 375 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/hogeheer499-commits/strix-halo-guide) · [官网](https://strixhaloguide.com/) · 个人维护

**AMD Strix Halo 本地 LLM 部署脚本与实测基准指南**

面向 AMD Ryzen AI MAX+ 395（Strix Halo，128GB 统一内存）主机的本地 LLM 部署指南：提供一键 setup.sh 脚本（修改 GRUB 启动参数、升级 Mesa/RADV、配置 Ollama Vulkan 环境变量），附带 boot/answer 两步校验脚本，以及 llama-bench 直测的单流生成速度基准表。数据来自一台 Beelink GTR9 Pro 与 13 台社区系统的证据汇总，覆盖 Vulkan/RADV、ROCm RPC、MTP 推测解码等路径。限制：脚本仅支持 128GB 内存 + Ubuntu 24.04，无自动回滚，全新硬件完整安装尚未验证。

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

- 一键 setup 脚本配置 Ollama Vulkan 并含启动与已知答案校验
- 基于 llama-bench 的单流基准：gpt-oss-120b 55.6 t/s 等实测行
- 汇总 13 台 Strix Halo 系统的社区实测与踩坑经验
- 维护者有 13 个开源项目的 19 个上游 PR 被合并

## 适用场景

- 在 Strix Halo 迷你主机上部署本地 LLM 并确认模型跑满 GPU
- 选购前按 RAM 容量和任务挑选模型与配置
- 排查 llama.cpp 批量参数、散热、IOMMU 等性能问题

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # Strix Halo Guide: AMD Ryzen AI MAX+ 395 Local LLM Setup & Benchmarks
> L10: This guide gives you one setup script and measurements from one 128GB Beelink GTR9 Pro. Community results are kept 
> L29: Run a local LLM on the GPU of a 128GB AMD Strix Halo / Ryzen AI MAX+ 395 (Radeon 8060S) with Ubuntu 24.04, Ollama a

## 星数曲线

```mermaid
xychart-beta
    title "hogeheer499-commits/strix-halo-guide 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-05"]
    y-axis "stars" 362 --> 376
    line [367, 363, 370, 372, 373, 372, 373, 374, 373, 374, 375, 375]
```

2026-11-02 367 → 2026-12-05 375（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `c912cdcb41b0` · [字段定义](../../DATASET.md)*
