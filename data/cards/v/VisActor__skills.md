# VisActor/skills

⭐ 492 · HTML · MIT · 推送 2026-12-02 · [GitHub](https://github.com/VisActor/skills) · [官网](https://www.visactor.com/skills) · 组织维护 · 中文 README

**面向 agent 的 VisActor 可视化技能包集：图表、数据故事、海报**

为支持 Skills 的 agent（Claude Code、Codex、WorkBuddy、Doubao Work 等）提供的一组可视化技能包，覆盖商业图表、仪表盘、滚动叙事数据故事、杂志风图文、人物海报等 12 个 skill；图表与表格类 skill 维护在 VChart/VTable 仓库中。每个 skill 自含指令、参考与脚本，可经 npx skills add、agent 内发送 URL 或 ZIP 手动导入安装。运行依赖宿主 agent 的文件系统/shell 工具与模型访问；部分 skill 另需 Python、Node.js 或 Chromium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个 skill 覆盖图表、仪表盘、数据故事、杂志、海报等形态
- 支持 agent URL 安装、npx skills add 命令行与 ZIP 手动导入三种途径
- 每个 skill 自含 SKILL.md、参考、模板与脚本，独立安装
- 附示例画廊，含提示词、输入与结果

## 适用场景

- 让 agent 用我的 CSV 生成可分享的 HTML 数据故事
- 为报告制作杂志风图文或人物传记海报
- 搭建含指标与筛选的业务仪表盘

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: VisActor Skills provides chart, dashboard, data story and poster tools for Claude Code, Codex, WorkBuddy, Doubao Wor
> L35: Each Skill can be installed separately and includes its instructions, references and scripts. The agent provides mo
> L103: - A host agent with filesystem/shell tools and its own model access; command-line installation also requires Node.

## 星数曲线

```mermaid
xychart-beta
    title "VisActor/skills 星数(近 16 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-03"]
    y-axis "stars" 470 --> 494
    line [473, 472, 475, 477, 480, 483, 484, 487, 488, 489, 490, 489, 490, 491, 492, 492]
```

2026-10-31 473 → 2026-12-03 492（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `c1b3e9c8c909` · [字段定义](../../DATASET.md)*
