# FeatherHunter/dsh-mattpocock-skills-deck

⭐ 482 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/FeatherHunter/dsh-mattpocock-skills-deck) · [官网](https://featherhunter.github.io/dsh-mattpocock-skills-deck/architecture/MattSkills-architecture.html) · 个人维护 · 中文 README

**DSH 插件：把 mattpocock/skills 变成任务面板管理 issue**

一个 DSH CLI 插件，安装后自带 mattpocock/skills v1.3.2 的 27 个技能，无需手动安装。将技能拆分出的任务以像素风卡片、任务板、胶囊状态栏等形式呈现在侧边栏，支持 GitHub、GitLab 与本地 Markdown 三种后端（后两者分别为受限与预览状态），提供多会话并发、环境自检、版本管理与标签配色等页面。依赖本机 gh 账号对仓库的 push/triage 权限操作 issue。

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

- 安装即内置 27 个技能（v1.3.2）并提供技能原文查看
- 任务板支持多工作区、多会话并发处理与一键注入 prompt
- GitHub / GitLab / 本地 Markdown 三种后端切换与环境逐项自检
- 六步初始化流程与简化的版本管理页面

## 适用场景

- 在 DSH 里用任务面板拆分并并发处理仓库 issue
- 新手想快速上手 mattpocock/skills 套件
- 需要按标签颜色管理 issue 工作流并跟踪改动

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: 让 mattpocock/skills 在 DSH 里化作游戏系统的任务面板。
> L21: npm install -g @deepseek-ai/dsh
> L54: 内置 27 个技能（v1.3.2）：同时提供技能原文，在使用过程中提供便利的学习原文途径。

## 星数曲线

```mermaid
xychart-beta
    title "FeatherHunter/dsh-mattpocock-skills-deck 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 371 --> 486
    line [380, 383, 391, 398, 401, 403, 412, 421, 420, 423, 426, 428, 434, 442, 447, 453, 456, 457, 460, 467, 468, 471, 474, 477]
```

2026-11-18 380 → 2026-12-17 477（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `aebf420b0eeb` · [字段定义](../../DATASET.md)*
