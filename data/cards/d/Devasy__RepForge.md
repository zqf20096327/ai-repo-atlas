# Devasy/RepForge

⭐ 13 · Dart · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Devasy/RepForge) · 个人维护

**面向健身者的离线训练记录 Android 应用，带可查自身数据的 AI 教练**

开源 Android 健身日志应用：记录组数/次数/重量/休息，跟踪趋势、估算 1RM 与个人记录，支持 Health Connect 数据与本地备份导出。AI 教练为可选功能，使用用户自备的 Gemini API key，通过 schema-aware SQL 只读查询训练与健康数据并生成图表；程序写入需显式批准。仓库同时提供可复用的 Dart agent 编排包（工作流图、检查点、审批、GenUI、Langfuse 追踪），作为 Flutter AI 应用参考实现。安装方式为 F-Droid、Google Play 或 APK；源码构建需 Flutter 3.50.0 与 Android 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可选 Gemini AI 教练：schema-aware SQL 只读查询训练数据并生成结构化视图
- MCP 配对桌面助手（Codex/Claude Code/Antigravity），写入需手机端批准
- 可复用 ai_orchestration 编排包：检查点、审批、执行预算、工具授权
- GenUI 组件注册表：将模型 JSON 渲染为本地图表与卡片

## 适用场景

- 离线记录健身房训练并查看进度趋势
- 让 AI 教练基于自己的训练史生成多周计划
- 把桌面 AI 编码助手接入手机训练数据做分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L18: RepForge helps you record what you did, see what changed, and decide what to do next. Log a gym session, follow a r
> L27: |Keep control of your data|Store records on-device and export/import backups. The optional built-in Coach uses your
> L149: Workout logging, routines, and standard analytics work locally. The optional AI coach and AI planning features sen

## 星数曲线

```mermaid
xychart-beta
    title "Devasy/RepForge 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-14", "2026-12-16", "2027-01-02"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-04 10 → 2027-01-02 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `32965ac37864` · [字段定义](../../DATASET.md)*
