# VisActor/skills

⭐ 492 · HTML · MIT · 推送 2026-12-02 · [GitHub](https://github.com/VisActor/skills) · [官网](https://www.visactor.com/skills) · 组织维护 · 中文 README

**为 Claude Code 等智能体提供图表、数据故事与海报生成的技能集**

面向支持 Skills 协议的智能体（Claude Code、Codex、WorkBuddy、豆包工作等）提供 13 个可独立安装的技能包，覆盖业务图表、数据故事、交互式叙事、杂志版式、自媒体配图、人物海报和 2D/3D 仪表盘等任务。每个技能包含 SKILL.md、参考文档、模板与脚本，可经 URL 安装、`npx skills add` 命令行或 ZIP 手动导入；运行依赖宿主智能体的文件系统/Shell 工具与模型访问，部分技能另需 Python、Node.js 或 Chromium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个可独立安装的技能，覆盖图表、数据故事、海报与仪表盘生成
- 支持 URL 安装、npx skills add 命令行与 ZIP 手动导入三种方式
- 相关 VChart/VTable 技能维护于库仓库，可从源直接安装
- 附示例画廊，含提示词、输入与可预览结果

## 适用场景

- 把 CSV 数据交给智能体生成可分享的 HTML 数据故事或 Web-PPT
- 为文章或传记生成杂志风格 HTML/PNG 系列或人物海报
- 搭建带指标、筛选与地图联动的业务仪表盘
- 制作旅行、美食、穿搭类自媒体图文帖子

## 场景标签

`代码生成` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: VisActor Skills provides chart, dashboard, data story and poster tools for Claude Code, Codex, WorkBuddy, Doubao Wor
> L38: Each Skill can be installed separately and includes its instructions, references and scripts. The agent provides mo
> L133: chart-storytelling generates HTML stories and Web-PPT with local scripts. Web-PPT runs in a browser; it is not a `

## 星数曲线

```mermaid
xychart-beta
    title "VisActor/skills 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 470 --> 494
    line [472, 475, 477, 480, 483, 484, 487, 488, 489, 490, 489, 490, 491, 492, 491, 492, 492]
```

2026-11-07 472 → 2026-12-07 492（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 low · 依据 README sha `ea1624236352` · [字段定义](../../DATASET.md)*
