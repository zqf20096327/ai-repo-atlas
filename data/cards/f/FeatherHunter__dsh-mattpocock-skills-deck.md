# FeatherHunter/dsh-mattpocock-skills-deck

⭐ 428 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/FeatherHunter/dsh-mattpocock-skills-deck) · [官网](https://featherhunter.github.io/dsh-mattpocock-skills-deck/architecture/MattSkills-architecture.html) · 个人维护 · 中文 README

**面向 DSH 的插件：把 mattpocock/skills 用作 issue 任务面板**

一个 DSH CLI 插件，安装即内置 mattpocock/skills v1.3.2 的 27 个工程与效率技能，并提供技能原文查看。核心机制是把技能工作流映射为侧边栏任务板：展示探索地图、实施地图与普通 ISSUE，通过任务拆分支持多工作区多会话并发。后端支持 GitHub 与 GitLab 的 issue，本地 Markdown 为预览版；使用 GitHub 后端需本机 gh 账号具备 push/triage 权限，只读权限下仅可浏览。另提供胶囊状态栏、需求落地流程、版本管理与标签配色设置。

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

- 安装即内置 mattpocock/skills v1.3.2 的 27 个技能并提供原文
- 任务板展示探索地图/实施地图/ISSUE，支持一键注入 prompt 与多会话并发
- 多后端：GitHub、GitLab、本地 Markdown（预览版），环境逐项自检
- 胶囊状态栏、六步初始化流程、版本管理与标签调色板

## 适用场景

- 在 DSH 中用任务板管理 GitHub/GitLab issue 并按技能流程拆分任务
- 新手通过技能详情页学习 mattpocock/skills 原始技能
- 多工作区多会话同时推进多个 issue

## 场景标签

 · 领域:开发工具/agent 工作流

## 证据(README 行号)

> L21: npm install -g @deepseek-ai/dsh
> L54: 内置 27 个技能（v1.3.2）：同时提供技能原文，在使用过程中提供便利的学习原文途径。
> L61: 根据办公环境不同提供多样后端：GitHub、本地 Markdown、GitLab。

## 星数曲线

```mermaid
xychart-beta
    title "FeatherHunter/dsh-mattpocock-skills-deck 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 204 --> 448
    line [251, 262, 265, 269, 274, 224, 320, 338, 343, 350, 359, 363, 369, 373, 380, 383, 391, 398, 401, 403, 412, 421, 420, 423, 426, 428, 428]
```

2026-10-29 251 → 2026-12-01 428（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c642664502e2` · [字段定义](../../DATASET.md)*
