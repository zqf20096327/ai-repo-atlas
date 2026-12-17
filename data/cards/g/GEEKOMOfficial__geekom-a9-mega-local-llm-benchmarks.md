# GEEKOMOfficial/geekom-a9-mega-local-llm-benchmarks

⭐ 18 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/GEEKOMOfficial/geekom-a9-mega-local-llm-benchmarks) · [官网](https://www.geekompc.com/geekom-a9-mega-mini-pc/) · 组织维护

**GEEKOM A9 Mega 迷你主机的本地 LLM 实测基准数据集**

面向 GEEKOM A9 Mega（AMD Ryzen AI Max+ 395/388）两款迷你主机终端用户，收录 100 条可复现的本地大模型推理实测记录，覆盖 llama.cpp 历史存档与 Strata 测量，含单机、双机级联与三机配置。内容按量化等级内存需求、保真度指标（Top-1/KLD）、逐设备实测性能（token/s、prefill、TTFT）组织，并公布设备配置、模型文件名、运行时设置及部分启动命令，未测项明确标注。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100 条实测记录：llama.cpp 存档 + 56 条 Strata 测量
- 量化等级→内存需求与保真度（Top-1/KLD）数据表
- 单机与 SSD 权重卸载下 128–128K 输入的长上下文实测数据
- 发布设备配置、模型文件名、运行时参数与部分启动命令

## 适用场景

- 选购 A9 Mega 395/388 前查实际推理性能数据
- 决定本地运行模型时选择哪档量化级别
- 按设备内存对照推荐模型清单选型

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This repository answers three questions for end customers, using data measured on physical GEEKOM hardware:
> L13: All performance data was measured on physical GEEKOM units. **Device configurations, model filenames, and runtime s
> L15: Full records for each device, including test commands, VRAM usage, and notes:

## 星数曲线

```mermaid
xychart-beta
    title "GEEKOMOfficial/geekom-a9-mega-local-llm-benchmarks 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 9 --> 19
    line [10, 12, 15, 16, 17, 18, 18]
```

2026-12-02 10 → 2026-12-17 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ba93c6c072f6` · [字段定义](../../DATASET.md)*
