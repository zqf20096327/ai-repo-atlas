# FeatherHunter/dsh-mattpocock-skills-deck

⭐ 497 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/FeatherHunter/dsh-mattpocock-skills-deck) · [官网](https://featherhunter.github.io/dsh-mattpocock-skills-deck/architecture/MattSkills-architecture.html) · 个人维护 · 中文 README

**DSH 插件：把 mattpocock/skills 27 个技能变成任务面板**

面向 DSH CLI 的插件，安装即内置 mattpocock/skills v1.3.2 的 27 个技能，无需手动安装。提供任务板（探索地图、实施地图、ISSUE 列表与单票详情）、胶囊状态栏、需求引导流程、技能面板（可注入 prompt 并查看技能原文）、多后端切换（GitHub/GitLab/本地 Markdown）与环境自检、版本管理页面、标签调色板及六步初始化流程。GitHub 后端操作依赖本机 gh 已登录账号的 push/triage 权限；本地 Markdown 后端为预览版，GitLab 后端尚待完善。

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

- 安装即内置 mattpocock/skills v1.3.2 的 27 个技能
- 任务板支持任务拆分后多工作区、多会话并发处理
- GitHub/GitLab/本地 Markdown 三种后端切换与环境逐项自检
- 技能面板提供技能原文便于学习

## 适用场景

- 在 DSH 里用任务面板管理 AI 处理 issue 的流程
- 新手学习 mattpocock/skills 技能套件时查看原文
- 拆分任务后多会话并发执行开发任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: 让 mattpocock/skills 在 DSH 里化作游戏系统的任务面板。
> L21: npm install -g @deepseek-ai/dsh
> L54: 内置 27 个技能（v1.3.2）：同时提供技能原文，在使用过程中提供便利的学习原文途径。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `61e92de7d66e` · [字段定义](../../DATASET.md)*
