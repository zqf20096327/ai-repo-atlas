# FeatherHunter/dsh-mattpocock-skills-deck

⭐ 493 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/FeatherHunter/dsh-mattpocock-skills-deck) · [官网](https://featherhunter.github.io/dsh-mattpocock-skills-deck/architecture/MattSkills-architecture.html) · 个人维护 · 中文 README

**DSH 插件：把 mattpocock/skills 变成任务面板，管理 GitHub/GitLab issue**

面向 DSH CLI 的插件，安装后自带 mattpocock/skills v1.3.2 的 27 个技能，无需手动安装。提供侧边栏任务板（探索地图/实施地图/普通 ISSUE 展示与一键注入 prompt）、胶囊状态栏、需求引导流程、技能面板、GitHub/本地 Markdown/GitLab 三种后端切换、环境自检、版本管理页面与标签调色板。GitHub 后端需本机 gh 已登录账号具备 push/triage 权限；本地 Markdown 后端为预览版，GitLab 后端尚待开发。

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
- 任务板支持技能拆分后的多工作区多会话并发处理
- GitHub / GitLab / 本地 Markdown 三种后端切换与逐项环境自检
- 提供版本管理（fetch/pull/push/commit）与标签调色板设置

## 适用场景

- 在 DSH 中用任务面板拆分并并发处理开发 issue
- 团队用 GitHub issue 流转标签管理任务状态
- 新手查看内置技能原文以学习该技能套件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: 让 mattpocock/skills 在 DSH 里化作游戏系统的任务面板。
> L30: DSH侧边栏-总览任务面板全貌。通过插件内置SKILLS的任务拆分，可以做到session并发处理。效率加倍省心。
> L61: 根据办公环境不同提供多样后端：GitHub、本地 Markdown、GitLab。

## 星数曲线

```mermaid
xychart-beta
    title "FeatherHunter/dsh-mattpocock-skills-deck 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 422 --> 499
    line [428, 434, 442, 447, 453, 456, 457, 460, 467, 468, 471, 474, 477, 482, 480, 481, 483, 484, 485, 484, 487, 488, 489, 493]
```

2026-12-01 428 → 2026-12-30 493（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `6f3d2eb6e472` · [字段定义](../../DATASET.md)*
