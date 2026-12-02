# FeatherHunter/dsh-mattpocock-skills-deck

⭐ 434 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/FeatherHunter/dsh-mattpocock-skills-deck) · [官网](https://featherhunter.github.io/dsh-mattpocock-skills-deck/architecture/MattSkills-architecture.html) · 个人维护 · 中文 README

**DSH 插件：把 27 个工程技能化作 issue 任务面板**

面向 DSH CLI 的插件，安装即内置 mattpocock/skills v1.3.2 的 27 个技能，无需手动安装。在 DSH 侧边栏提供任务板、状态栏胶囊、需求引导（探索/实施流程）、技能面板、多后端（GitHub/GitLab/本地 Markdown，后者为预览版）、版本管理与外观设置；通过内置技能做任务拆分，支持多工作区多会话并发处理。GitHub 后端需本机 gh 账号具备 push/triage 权限，只读账号仅可浏览。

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

- 安装即内置 mattpocock/skills v1.3.2 的 27 个技能并提供原文查看
- 任务板按技能拆分任务，支持多工作区多会话并发处理
- GitHub、GitLab、本地 Markdown 三种后端，环境逐项自检
- 六步初始化流程与版本管理（fetch/pull/push/add/commit、提交历史、工作树）

## 适用场景

- 在 DSH 里把 GitHub/GitLab issue 拆成可并发执行的任务面板
- 新手通过技能原文页面学习 mattpocock/skills 的用法
- 在插件内完成版本管理与工作区初始化

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: 让 mattpocock/skills 在 DSH 里化作游戏系统的任务面板。
> L30: DSH侧边栏-总览任务面板全貌。通过插件内置SKILLS的任务拆分，可以做到session并发处理。效率加倍省心。
> L54: 内置 27 个技能（v1.3.2）：同时提供技能原文，在使用过程中提供便利的学习原文途径。

## 星数曲线

```mermaid
xychart-beta
    title "FeatherHunter/dsh-mattpocock-skills-deck 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 203 --> 455
    line [262, 265, 269, 274, 224, 320, 338, 343, 350, 359, 363, 369, 373, 380, 383, 391, 398, 401, 403, 412, 421, 420, 423, 426, 428, 434]
```

2026-10-30 262 → 2026-12-02 434（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `84cba48cfa9b` · [字段定义](../../DATASET.md)*
