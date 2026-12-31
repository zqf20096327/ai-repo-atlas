# FeatherHunter/dsh-mattpocock-skills-deck

⭐ 497 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/FeatherHunter/dsh-mattpocock-skills-deck) · [官网](https://featherhunter.github.io/dsh-mattpocock-skills-deck/architecture/MattSkills-architecture.html) · 个人维护 · 中文 README

**DSH 插件：把 mattpocock/skills 变成任务面板管理 issue**

面向 DeepSeek 官方 DSH CLI 的插件，安装即内置 mattpocock/skills v1.3.2 的 27 个技能，无需手动安装。将技能工作流转化为侧边栏任务板：展示探索地图、实施地图与普通 issue 列表，支持一键注入 prompt、多工作区多会话并发处理、单票详情查看、胶囊状态栏、六步初始化流程、GitHub/本地 Markdown/GitLab 三种后端切换与环境自检，并附带版本管理（fetch/pull/push/commit/工作树）与标签调色板设置。本地 Markdown 后端为预览版，GitLab 尚无人力开发。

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

- 安装即内置 27 个 mattpocock/skills v1.3.2 技能，并提供技能原文查看
- 侧边栏任务板支持任务拆分、多工作区多会话并发与一键注入 prompt
- GitHub / 本地 Markdown / GitLab 三种后端切换与环境逐项自检
- 内置版本管理页面：改动、提交历史与工作树

## 适用场景

- 在 DSH 中用任务面板批量拆分并并发处理 GitHub issue
- 新手通过内置技能原文学习 mattpocock/skills 套件
- 需要 issue 处理与版本管理一体的工作台

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: npm install -g @deepseek-ai/dsh
> L30: DSH侧边栏-总览任务面板全貌。通过插件内置SKILLS的任务拆分，可以做到session并发处理。效率加倍省心。
> L61: 根据办公环境不同提供多样后端：GitHub、本地 Markdown、GitLab。

## 星数曲线

```mermaid
xychart-beta
    title "FeatherHunter/dsh-mattpocock-skills-deck 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 428 --> 503
    line [434, 442, 447, 453, 456, 457, 460, 467, 468, 471, 474, 477, 482, 480, 481, 483, 484, 485, 484, 487, 488, 489, 493, 497]
```

2026-12-02 434 → 2026-12-31 497（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `803899bcbdb9` · [字段定义](../../DATASET.md)*
