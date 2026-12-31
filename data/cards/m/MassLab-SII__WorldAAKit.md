# MassLab-SII/WorldAAKit

⭐ 1,030 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/MassLab-SII/WorldAAKit) · [官网](https://worldaa.sii.sh.cn/) · 组织维护 · 中文 README

**世界模型统一评测工具包：一套框架跨四类任务评测模型**

实现 WorldAA 框架的开源评测工具包，覆盖视觉理解、媒体生成、交互式世界响应与机器人闭环控制四条评测轨道（T1–T4），按八个能力维度组织。核心机制：模型与基准各自以适配器插件独立集成，通过协议声明匹配，框架在执行前验证兼容性、编排隔离运行时、支持按样本断点续跑，并记录哈希校验的可溯源证据。安装需 Python 3.10+，以 CLI（worldaakit）驱动，示例含多 GPU 分布式评测配置。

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

- 四条评测轨道共享同一声明与调用模型（T1–T4、C1–C8 分类法）
- 协议驱动的解耦集成：新增模型/基准/协议无需改动匹配与执行逻辑
- 按样本 ID 的断点续跑与哈希校验的可溯源运行记录
- worldaakit serve 支持本地部署服务，模型插件可接入远程 API

## 适用场景

- 将 VLM、视频生成、世界模型、VLA 模型放到统一的基准矩阵下评测
- 为 LIBERO、RoboTwin、RoboDojo 等机器人基准接入自研策略模型
- 中断后恢复长耗时评测并保留逐样本预测证据
- 生成/评分拆分到不同机器的分阶段评测流水线

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: **WorldAAKit** is the open-source evaluation toolkit implementing **WorldAA** (World Artificial Analysis) — a unifi
> L20: - 🎯 **One interface across four evaluation tracks.** Visual understanding, media generation, interactive world resp
> L31: - **Offline evaluation** invokes `predict` per sample (e.g., CV-Bench sends images and questions to the model and c

## 星数曲线

```mermaid
xychart-beta
    title "MassLab-SII/WorldAAKit 星数(近 19 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 1124
    line [83, 141, 180, 213, 250, 278, 290, 320, 368, 409, 481, 551, 626, 689, 740, 791, 854, 972, 1030]
```

2026-12-12 83 → 2026-12-31 1,030（+947）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `56aa66e669b2` · [字段定义](../../DATASET.md)*
