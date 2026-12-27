# SAXEM1997/dsh-ppt-master-wrapper

⭐ 23 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/SAXEM1997/dsh-ppt-master-wrapper) · 个人维护 · 中文 README

**把 ppt-master 技能集封装为 DeepSeek Harness 插件**

面向 DeepSeek Harness (DSH) 宿主的包装层插件：将上游 ppt-master 演示文稿技能集逐字节 vendor 进 DSH，注册技能与三个生命周期工具（信息查询、环境自检、依赖安装），提供可选 venv 解释器隔离、插件页图形化配置卡片与工具按工作区可见范围控制，并附一键同步上游版本的脚本（含完整性门与结构变化检测）。前置依赖包括 DSH ≥ 0.2.2-rc.1、Node.js ≥ 22.12、Python ≥ 3.10；venv 隔离仅支持 POSIX 布局，Windows 需用系统模式。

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

- vendored 技能与上游 release 逐字节一致，通过上游 attribution_guard.py 完整性门
- 三个生命周期工具：ppt_master_info / check_env / setup_deps（幂等装依赖）
- 可选 venv 解释器隔离与配置热更新（插件页卡片保存免重启生效）
- sync-upstream.mjs 一键同步上游，含完整性门与结构变化人工确认流程

## 适用场景

- 在 DSH 宿主中安装并运行 ppt-master 技能生成/重构 PPTX
- 容器场景下用 venv 模式隔离上游脚本的 Python 解释器
- 多工作区环境下按名单收窄 ppt 工具的可见范围
- 跟踪上游 ppt-master 新版本并自动同步到插件

## 场景标签

 · 领域:AI agent 工具链/演示文稿

## 证据(README 行号)

> L9: 上游技能集本身是一个完整的 AI 演示文稿工作流（生成 / 重构 / 美化 PPTX、Brand·Style·Layout·Deck 工作区、原生模板填充）。本包装层不做任何内容改写，只负责**把它可靠地装进 DSH**：注册技能、
> L26: 技能面由 `index.js` 经 `ctx.skills` 注册：vendor 的 `ppt-master` 技能＋两个**内存合成、不落盘**的入口技能——`ppt-master-env`（解释器路由入口）与 `ppt-cre
> L34: |**DeepSeek Harness**|运行宿主|插件本体需 **DSH ≥ 0.2.2-rc.1**（`engines.dsh` + 装载期能力自检双重把关）：0.2.2 用步骤级 `when`，0.3.0 起用 `tool

## 星数曲线

```mermaid
xychart-beta
    title "SAXEM1997/dsh-ppt-master-wrapper 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 12 --> 24
    line [13, 14, 15, 14, 15, 17, 18, 20, 21, 22, 23, 23]
```

2026-11-28 13 → 2026-12-27 23（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `dcf733635e1a` · [字段定义](../../DATASET.md)*
