# Lowaltitudeflight/local-llm-tuning-guide

⭐ 109 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/Lowaltitudeflight/local-llm-tuning-guide) · [官网](https://lowaltitudeflight.github.io/local-llm-tuning-guide/) · 个人维护 · 中文 README

**无 NVLink 多卡机器跑本地 LLM 的参数决策指南**

面向在单机 2–8 张 PCIe 互联 GPU（无 NVLink）上做 LLM 推理部署的运维者，给出 TP/PP/EP/副本、量化、投机解码、KV cache 等配置决策。每条结论带证据分级（Measured/Derivable/Open）并记录可复现条件；提供拓扑检测脚本 detect_topology.py、参数规划器 planner.py 与 bench/run_matrix.py 测量工具；内容英中双语。明确不覆盖多节点 fabric、训练与模型质量排名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条结论附证据分级（实测/可推导/待补）与可复现条件
- 提供拓扑检测与参数规划脚本（detect_topology.py、planner.py）
- 包含 9 个失败配置记录与 KV 每 token 实测数值
- 结论英中双语呈现

## 适用场景

- 在一台 PCIe 互联的多 GPU 机器上为模型选择并行与 KV 配置起点
- 已有基准数字时判断其能否迁移到自己的机器
- 部署新机器时按拓扑匹配最近的配置 recipe

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L9: **Decisions, not theory, for multi-GPU LLM serving on PCIe machines without NVLink.**
> L37: This project supplies the missing half: **binding each conclusion to the conditions under which it is valid.**
> L42: - You are choosing TP / PP / EP / replicas, quantization, or KV settings and want a starting point with its evidenc

## 星数曲线

```mermaid
xychart-beta
    title "Lowaltitudeflight/local-llm-tuning-guide 星数(近 16 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 35 --> 126
    line [42, 67, 77, 87, 97, 105, 118, 119, 114, 80, 82, 97, 98, 100, 106, 106]
```

2026-11-08 42 → 2026-12-08 106（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9a364cd2f62d` · [字段定义](../../DATASET.md)*
