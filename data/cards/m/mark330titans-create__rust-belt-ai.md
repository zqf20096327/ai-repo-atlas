# mark330titans-create/rust-belt-ai

⭐ 7 · HTML · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mark330titans-create/rust-belt-ai) · 个人维护

**教你在 DDR3 老工作站+二手数据中心卡上搭建本地推理机的 field guide**

一份来自实际组装经验的指南仓库，介绍如何用 DDR3 时代的工作站与服务器（HP Z 系列、Dell Precision/PowerEdge、Supermicro X9）搭配二手数据中心 GPU（Tesla P100/P40/V100/M40）在约 $150–$500 预算内搭建本地推理机。内容按置信度标签（measured/community/unverified）组织，覆盖硬件选购要点、启动陷阱（Above-4G 解码、ECC 内存、供电接口）、三档预算配置表，并附 AGENT.md 供 AI agent 引导用户访谈、决策与运行只读诊断脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 按 [measured]/[community]/[unverified] 置信度标签组织全部结论
- 三档预算配置表（$150–$600）及对应模型吞吐数据
- AGENT.md 提供 agent 访谈脚本、决策树与只读诊断脚本 scripts/check-machine.sh
- 梳理硬件启动陷阱清单（Above-4G、ECC、供电、散热）

## 适用场景

- 低预算搭建本地私有推理机前做硬件选型参考
- 让 AI agent 按指南诊断现有机器是否适合做推理主机
- 查阅二手数据中心 GPU 的价格与性能记录

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: A field guide to building inference machines from DDR3-era workstations and servers (HP Z-series, Dell Precision/Pow
> L31: Point your agent at **`AGENT.md`**. It contains an interview script, a decision tree, verification rules (including

## 星数曲线

```mermaid
xychart-beta
    title "mark330titans-create/rust-belt-ai 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-13", "2026-12-20", "2026-12-24"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 6, 7, 7]
```

2026-12-03 3 → 2026-12-24 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `86829568f137` · [字段定义](../../DATASET.md)*
