# MassLab-SII/WorldAAKit

⭐ 1,146 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/MassLab-SII/WorldAAKit) · [官网](https://worldaa.sii.sh.cn/) · 组织维护

**世界模型统一评测工具包：覆盖理解、生成、交互与机器人控制**

实现 WorldAA 框架的开源评测工具包，按四类任务（T1–T4）、八个能力维度组织，覆盖五种模型范式（VLM、Video、GWM、WAM、VLA）。核心机制是协议驱动的解耦集成：模型与基准各自以适配器声明支持的协议，框架执行前验证兼容性，运行隔离环境中并逐样本断点续跑、记录哈希校验的可溯源证据。支持离线评测（predict）与闭环仿真评测（rollout），内置 CLI 用于目录查询、dry-run 计划与套件运行。需要 Python 3.10+，示例含单机与多 GPU 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四条评测轨道统一接口：视觉理解、媒体生成、交互世界响应、闭环机器人控制
- 协议驱动匹配：模型实现基准接受的协议即可组合评测，无需成对兼容表
- 逐样本断点续跑与哈希校验的可溯源运行记录
- CLI 支持兼容性矩阵查询与 dry-run 预检（runnable/needs_setup/blocked/not_applicable）

## 适用场景

- 对视觉语言模型在 CV-Bench 等基准上批量评测打分
- 在 LIBERO/RoboTwin/RoboDojo 等仿真环境闭环评测机器人策略
- 接入已部署模型或商业 API 跑统一基准对比
- 评测中断后复用有效预测续跑同一实验

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: **WorldAAKit** is the open-source evaluation toolkit implementing **WorldAA** (World Artificial Analysis) — a unifi
> L27: - 🎯 **One interface across four evaluation tracks.** Visual understanding, media generation, interactive world resp
> L40: - **Independent integration** relies solely on shared protocols. If a model implements at least one protocol accept

## 星数曲线

```mermaid
xychart-beta
    title "MassLab-SII/WorldAAKit 星数(近 21 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 1178
    line [83, 141, 180, 213, 250, 278, 290, 320, 368, 409, 481, 551, 626, 689, 740, 791, 854, 972, 1030, 1079, 1079]
```

2026-12-12 83 → 2027-01-02 1,079（+996）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0e8803ae450a` · [字段定义](../../DATASET.md)*
