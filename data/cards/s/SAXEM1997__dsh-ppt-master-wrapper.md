# SAXEM1997/dsh-ppt-master-wrapper

⭐ 23 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/SAXEM1997/dsh-ppt-master-wrapper) · 个人维护 · 中文 README

**把 ppt-master 技能集封装为 DeepSeek Harness 插件**

将上游 hugohe3/ppt-master AI 演示文稿技能集逐字节 vendor 封装为 DeepSeek Harness (DSH) 插件：注册技能与两个内存合成入口技能，暴露三个生命周期工具（信息查询、环境自检、幂等安装 Python 依赖），提供可选 venv 解释器隔离、插件页图形化配置卡片与工具可见范围控制。纯 Node 内置模块实现，无 npm 运行时依赖；支持脚本一键同步上游版本并通过完整性门校验。需 DSH ≥ 0.2.2-rc.1、Node ≥ 22.12 与 Python ≥ 3.10。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- vendor 目录与上游 release 逐字节一致，通过 attribution_guard.py 完整性门
- 三个生命周期工具：ppt_master_info / check_env / setup_deps（幂等装依赖）
- 可选 venv 解释器隔离（仅 POSIX 布局）与个人模板目录链接保护
- 插件页配置卡片免重启热更新，支持按工作区收窄工具可见范围

## 适用场景

- 在 DeepSeek Harness 中安装并使用 ppt-master 的 PPT 生成工作流
- 容器环境中为上游脚本提供隔离的 venv 解释器
- 升级插件时保留个人母版/模板不被覆盖
- 多工作区场景下限制 PPT 工具只在指定工作区可见

## 场景标签

 · 领域:AI Agent 插件/技能封装

## 证据(README 行号)

> L7: **把上游 ppt-master 技能集忠实封装为 DeepSeek Harness (DSH) 插件** —— 逐字节 vendor、零改写、零运行时依赖、可一键同步上游。
> L9: 上游技能集本身是一个完整的 AI 演示文稿工作流（生成 / 重构 / 美化 PPTX、Brand·Style·Layout·Deck 工作区、原生模板填充）。本包装层不做任何内容改写，只负责**把它可靠地装进 DSH**：注册技能、
> L26: 技能面由 `index.js` 经 `ctx.skills` 注册：vendor 的 `ppt-master` 技能＋两个**内存合成、不落盘**的入口技能——`ppt-master-env`（解释器路由入口）与 `ppt-cre

## 星数曲线

```mermaid
xychart-beta
    title "SAXEM1997/dsh-ppt-master-wrapper 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 11 --> 24
    line [12, 13, 14, 15, 14, 15, 17, 18, 20, 21, 22, 23]
```

2026-11-26 12 → 2026-12-25 23（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `18d73659dc5d` · [字段定义](../../DATASET.md)*
