# 7-Blocks/Kepler

⭐ 94 · TypeScript · 推送 2026-11-19 · [GitHub](https://github.com/7-Blocks/Kepler) · [官网](https://kepler.7block.in) · 组织维护

**AI 驱动的空间交通管理平台：监测卫星、碎片并预测碰撞风险**

Kepler 是一个空间交通管理平台，提供实时轨道可视化、卫星与碎片追踪、基于 AI 的碰撞预测、交会分析、风险评估、自主规避机动建议和空间天气监控，并以仪表盘形式聚合展示。技术栈为 React/TypeScript/CesiumJS 前端 + FastAPI/PostgreSQL 后端，AI 部分使用 OpenAI API、LangGraph、Scikit-learn，数据来自 Space-Track、CelesTrak、NASA DONKI、NOAA SWPC。支持 Docker Compose 与手动部署，MIT 许可，由 7-Blocks 维护，README 主体为贡献流程说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 碰撞预测与多 Agent 决策系统（LangGraph + OpenAI API）
- CesiumJS 数字地球实时轨道可视化
- 对接 Space-Track、CelesTrak、NASA DONKI、NOAA SWPC 数据源
- 提供数据库种子脚本生成示例卫星/遥测/交会记录

## 适用场景

- 监测卫星与空间碎片并评估轨道碰撞风险
- 生成碰撞规避机动建议
- 可视化实时轨道数据与空间天气
- 本地搭建空间交通管理演示系统

## 场景标签

 · 领域:航天/空间数据分析

## 证据(README 行号)

> L49: Kepler is an AI-powered Orbital Intelligence Platform designed to monitor satellites, track space debris, predict c
> L74: * ⚠️ AI-Based Collision Prediction
> L76: * 🤖 Multi-Agent AI Decision System

## 星数曲线

```mermaid
xychart-beta
    title "7-Blocks/Kepler 星数(近 17 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-28"]
    y-axis "stars" 47 --> 101
    line [54, 57, 59, 58, 51, 58, 61, 82, 85, 87, 88, 95, 96, 97, 95, 94, 94]
```

2026-10-26 54 → 2026-11-28 94（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `7d0bc8efd175` · [字段定义](../../DATASET.md)*
