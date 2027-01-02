# SAXEM1997/dsh-ppt-master-wrapper

⭐ 25 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/SAXEM1997/dsh-ppt-master-wrapper) · 个人维护 · 中文 README

**把 ppt-master 技能集封装为 DeepSeek Harness 插件**

包装层项目：将上游 ppt-master 的 AI 演示文稿技能集逐字节 vendor 进 DeepSeek Harness 插件体系，不改写内容，只提供技能注册、三个生命周期工具（信息查询/环境自检/依赖安装）、可选 venv 解释器隔离、插件页图形化配置卡片与工具可见范围控制。提供 sync-upstream 脚本一键同步上游新版本并通过 attribution_guard 完整性门。PPT 生成能力全部来自上游技能集；运行需 DSH ≥0.2.2-rc.1 宿主与 Node ≥22.12、Python ≥3.10。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- vendor 的 skills/ppt-master/ 与上游 release 逐字节一致，通过上游完整性门
- 三个 venv 感知的生命周期工具：ppt_master_info / check_env / setup_deps
- 可选 venv 解释器隔离（POSIX 布局）与插件页中英双语配置卡片，保存免重启生效
- scripts/sync-upstream.mjs 自动同步上游（完整性门+结构变化检测+退出码体系）

## 适用场景

- 在 DeepSeek Harness 会话中让 agent 生成、重构、美化 PPTX
- 需要隔离 Python 解释器环境的 DSH 插件使用场景
- 跟踪并同步上游 ppt-master 的新版本发布

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: **把上游 ppt-master 技能集忠实封装为 DeepSeek Harness (DSH) 插件** —— 逐字节 vendor、零改写、零运行时依赖、可一键同步上游。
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `8348d521d5a7` · [字段定义](../../DATASET.md)*
