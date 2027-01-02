# SAXEM1997/dsh-ppt-master-wrapper

⭐ 25 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/SAXEM1997/dsh-ppt-master-wrapper) · 个人维护 · 中文 README

**把上游 ppt-master 技能集封装为 DeepSeek Harness 插件**

本插件不做内容改写，将上游 ppt-master（AI 演示文稿工作流：生成/重构/美化 PPTX）逐字节 vendor 并注册进 DeepSeek Harness：提供三个生命周期工具（信息查询、环境自检、幂等安装 Python 依赖）、可选 venv 解释器隔离、插件页中英双语配置卡片（保存免重启生效）与工具可见范围控制，并支持一键同步上游新版本（含完整性门与结构变化检测）。前置依赖 DSH ≥ 0.2.2-rc.1、Node ≥ 22.12、python3 ≥ 3.10。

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

- vendor 的技能目录与上游 release 逐字节一致，通过上游 attribution_guard.py 完整性门
- 三个生命周期工具：ppt_master_info / ppt_master_check_env / ppt_master_setup_deps
- 可选 venv 解释器隔离（仅 POSIX 布局）与个人模板目录外置（升级不丢）
- scripts/sync-upstream.mjs 一键同步上游，含完整性门与退出码体系

## 适用场景

- 在 DSH 中让 agent 调用 ppt-master 技能生成和美化 PPTX
- 容器场景下用 venv 隔离为上游脚本提供独立解释器
- 多工作区环境下限制 PPT 工具只在指定工作区可见
- 跟踪上游 ppt-master 新版本并自动同步 vendor 目录

## 场景标签

 · 领域:AI 生态/插件与技能集成

## 证据(README 行号)

> L9: 上游技能集本身是一个完整的 AI 演示文稿工作流（生成 / 重构 / 美化 PPTX、Brand·Style·Layout·Deck 工作区、原生模板填充）。本包装层不做任何内容改写，只负责**把它可靠地装进 DSH**：注册技能、
> L26: 技能面由 `index.js` 经 `ctx.skills` 注册：vendor 的 `ppt-master` 技能＋两个**内存合成、不落盘**的入口技能——`ppt-master-env`（解释器路由入口）与 `ppt-cre

## 星数曲线

```mermaid
xychart-beta
    title "SAXEM1997/dsh-ppt-master-wrapper 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 26
    line [13, 14, 15, 14, 15, 17, 18, 20, 21, 22, 23, 24, 25, 25]
```

2026-12-03 13 → 2027-01-02 25（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `d1b142a6e664` · [字段定义](../../DATASET.md)*
