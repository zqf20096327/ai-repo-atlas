# FeatherHunter/dsh-mattpocock-skills-deck

⭐ 467 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/FeatherHunter/dsh-mattpocock-skills-deck) · [官网](https://featherhunter.github.io/dsh-mattpocock-skills-deck/architecture/MattSkills-architecture.html) · 个人维护 · 中文 README

**DSH 插件：把 mattpocock/skills 用作 issue 任务面板**

面向 DSH CLI 的插件，安装后自带 mattpocock/skills v1.3.2 的 27 个技能并提供技能原文查看。提供侧边栏任务板，将 GitHub/GitLab issue 拆分为探索地图、实施地图等任务卡片，支持多工作区多会话并发；还包含对话胶囊状态栏、需求引导流程、GitHub/本地 Markdown/GitLab 三种后端切换、环境自检、版本管理与标签调色板。限制：GitHub 后端需本机 gh 账号具备 push/triage 权限；本地 Markdown 后端为预览版，GitLab 后端缺开发人力。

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

- 安装即内置 mattpocock/skills v1.3.2 的 27 个技能，附技能原文学习面板
- 侧边栏任务板：issue 拆分为地图任务卡片，支持多会话并发与一键注入 prompt
- GitHub/GitLab/本地 Markdown 多后端切换与环境逐项自检
- 版本管理页面展示 fetch/pull/push/commit、提交历史与工作树

## 适用场景

- 在 DSH 中用任务面板管理并并发处理仓库 issue
- 新手直接上手 mattpocock/skills 技能套件并对照原文学习
- 用标签颜色调色板定制 issue 状态的视觉呈现

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L6: 让 mattpocock/skills 在 DSH 里化作游戏系统的任务面板。
> L30: DSH侧边栏-总览任务面板全貌。通过插件内置SKILLS的任务拆分，可以做到session并发处理。效率加倍省心。
> L61: 根据办公环境不同提供多样后端：GitHub、本地 Markdown、GitLab。

## 星数曲线

```mermaid
xychart-beta
    title "FeatherHunter/dsh-mattpocock-skills-deck 星数(近 26 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 331 --> 479
    line [343, 350, 359, 363, 369, 373, 380, 383, 391, 398, 401, 403, 412, 421, 420, 423, 426, 428, 434, 442, 447, 453, 456, 457, 460, 467]
```

2026-11-11 343 → 2026-12-10 467（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1c10b030bfd7` · [字段定义](../../DATASET.md)*
