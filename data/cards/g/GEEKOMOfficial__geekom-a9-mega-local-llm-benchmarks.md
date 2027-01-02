# GEEKOMOfficial/geekom-a9-mega-local-llm-benchmarks

⭐ 21 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/GEEKOMOfficial/geekom-a9-mega-local-llm-benchmarks) · [官网](https://www.geekompc.com/geekom-a9-mega-mini-pc/) · 组织维护

**GEEKOM A9 Mega 迷你主机的本地 LLM 实测基准数据集**

由 GEEKOM 发布的本地 LLM 推理基准记录库，针对 A9 Mega 395（128 GB）与 388（64 GB）两款迷你主机，收录 100 条可复现的 llama.cpp 与 Strata 测试记录，覆盖单机、双机与三机部署。内容回答三个问题：选什么量化级别、各机型实测性能、每台设备选什么模型。数据含生成速度、prompt 处理速度与 TTFT，并附设备配置、模型文件名、运行时设置与部分启动命令，未测试项明确标注。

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

- 100 条单节点/双节点/三节点的实测记录，附配置与部分启动命令
- 量化级别与内存需求、保真度（Top-1/KLD）对照表
- Strata 在 64 GB 388 上经 SSD 权重卸载运行 111.4 GB 4-bit 模型
- 395 与 388 各自的推荐模型清单（第 5 节）

## 适用场景

- 购买前查询 A9 Mega 395/388 跑指定量化模型的速度与 TTFT
- 参考官方推荐配置在本机复现测试
- 对比不同量化级别在内存与保真度之间的取舍

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This repository answers three questions for end customers, using data measured on physical GEEKOM hardware:
> L13: All performance data was measured on physical GEEKOM units. **Device configurations, model filenames, and runtime s

## 星数曲线

```mermaid
xychart-beta
    title "GEEKOMOfficial/geekom-a9-mega-local-llm-benchmarks 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 22
    line [10, 12, 15, 16, 17, 18, 19, 21, 21]
```

2026-12-03 10 → 2027-01-02 21（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `955a5d4a6dfc` · [字段定义](../../DATASET.md)*
