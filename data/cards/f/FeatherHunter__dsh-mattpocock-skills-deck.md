# FeatherHunter/dsh-mattpocock-skills-deck

⭐ 471 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/FeatherHunter/dsh-mattpocock-skills-deck) · [官网](https://featherhunter.github.io/dsh-mattpocock-skills-deck/architecture/MattSkills-architecture.html) · 个人维护 · 中文 README

**DSH 插件：把 mattpocock/skills 变成 issue 任务面板**

面向 DSH CLI 用户的插件，安装即内置 mattpocock/skills v1.3.2 的 27 个技能并提供技能原文查看。核心机制：将 GitHub/GitLab issue 与本地 Markdown 经技能拆分为任务地图，在侧边栏任务板展示探索/实施地图与单票详情，支持一键注入 prompt、多工作区多会话并发、胶囊状态栏、环境自检、六步初始化流程与版本管理页面。GitHub 后端需本机 gh 账号具备 push/triage 权限；本地 Markdown 后端为预览版，GitLab 后端尚缺人力完善。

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

- 内置 27 个技能（v1.3.2）并附原文供学习
- 任务板支持任务拆分与多会话并发执行
- GitHub、本地 Markdown、GitLab 三种后端切换与环境逐项自检
- 六步初始化流程与简化版本管理页面

## 适用场景

- 在 DSH 中用任务面板管理 GitHub/GitLab issue
- 把需求拆分后多会话并发处理
- 新手在学习 mattpocock/skills 时查看技能原文

## 场景标签

`编码 Agent` `工作流自动化` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L6: 让 mattpocock/skills 在 DSH 里化作游戏系统的任务面板。
> L30: DSH侧边栏-总览任务面板全貌。通过插件内置SKILLS的任务拆分，可以做到session并发处理。效率加倍省心。
> L54: 内置 27 个技能（v1.3.2）：同时提供技能原文，在使用过程中提供便利的学习原文途径。

## 星数曲线

```mermaid
xychart-beta
    title "FeatherHunter/dsh-mattpocock-skills-deck 星数(近 25 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 353 --> 481
    line [363, 369, 373, 380, 383, 391, 398, 401, 403, 412, 421, 420, 423, 426, 428, 434, 442, 447, 453, 456, 457, 460, 467, 468, 471]
```

2026-11-14 363 → 2026-12-13 471（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `0e6958ce373f` · [字段定义](../../DATASET.md)*
