# lgarciamarrero92/ha-nilm

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/lgarciamarrero92/ha-nilm) · [官网](https://ha-nilm.bigwicho.com/) · 个人维护

**Home Assistant 用户：由总功率传感器本地估计各电器用电与活动**

为 Home Assistant 提供的非侵入式负荷监测（NILM）方案：以一个总功率传感器和 HA 历史记录为输入，通过短时引导式训练学习电器模式，再实时估计各电器的开关状态、功率与累计能耗，并发布为实体供仪表盘、自动化与能源面板使用。由两个服务组成：NILM 推理服务与 NILM Training Server 训练服务，二者可分别以 HA OS 应用或 Docker 容器运行；训练范围限最近 7 天，实体约每 8 秒更新。README 明确其输出为估计值而非直接分路计量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 由单一总功率传感器估计各电器活动与能耗，全部本地运行
- 训练与推理拆分为两个服务，模型训练完成后可停用训练服务
- 支持单相与多相/多传感器电表，可分别查看或聚合显示
- 提供 UI 完成传感器选择、训练任务管理与预测预览

## 适用场景

- 无需逐个安装智能插座即可了解各电器耗电占比
- 在 HA 能源面板和仪表盘中展示估计的电器用电
- 基于估计的电器开关实体搭建自动化

## 场景标签

 · 领域:智能家居/能源监测

## 证据(README 行号)

> L15: HA-NILM learns your appliance patterns during a short guided training phase, then uses them to estimate real-time a
> L30: NILM estimates appliance behavior from one aggregate mains power sensor. It provides useful estimation, not direct 
> L57: - Runs live NILM inference.

## 星数曲线

```mermaid
xychart-beta
    title "lgarciamarrero92/ha-nilm 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-29"]
    y-axis "stars" 73 --> 84
    line [74, 76, 77, 78, 79, 80, 81, 83, 83]
```

2026-11-30 74 → 2026-12-29 83（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `79e8dc82e708` · [字段定义](../../DATASET.md)*
