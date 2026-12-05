# FeatherHunter/dsh-mattpocock-skills-deck

⭐ 453 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/FeatherHunter/dsh-mattpocock-skills-deck) · [官网](https://featherhunter.github.io/dsh-mattpocock-skills-deck/architecture/MattSkills-architecture.html) · 个人维护 · 中文 README

**DSH 的 mattpocock/skills 任务面板插件：可视化管理 issue 工作流**

面向 DSH CLI 的插件，安装即内置 mattpocock/skills v1.3.2 的 27 个技能，把技能工作流呈现为游戏式任务面板。功能包括任务板（探索/实施地图与普通 issue 分列、一键注入 prompt、多工作区多会话并发）、胶囊状态栏、新增需求引导流程、技能面板（可查看原文）、GitHub/本地 Markdown/GitLab 三种后端切换与环境自检、简化版本管理与标签调色板。GitHub 后端需本机 gh 登录账号具备 push/triage 权限；本地 Markdown 为预览版，GitLab 尚无人力开发。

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

- 安装即内置 mattpocock/skills v1.3.2 的 27 个技能，无需手动安装
- 任务板支持技能任务拆分与多工作区多会话并发执行
- 支持 GitHub、本地 Markdown、GitLab 三种后端与环境逐项自检
- 提供技能原文查看面板与一键 prompt 注入

## 适用场景

- 在 DSH 侧边栏可视化管理 GitHub issue 与任务拆分
- 新手学习 mattpococck/skills 套件的原始技能说明
- 多会话并发处理大量拆分后的开发任务

## 场景标签

 · 领域:开发者工具/Agent 工作流

## 证据(README 行号)

> L6: 让 mattpocock/skills 在 DSH 里化作游戏系统的任务面板。
> L21: npm install -g @deepseek-ai/dsh
> L61: 根据办公环境不同提供多样后端：GitHub、本地 Markdown、GitLab。

## 星数曲线

```mermaid
xychart-beta
    title "FeatherHunter/dsh-mattpocock-skills-deck 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 202 --> 475
    line [274, 224, 320, 338, 343, 350, 359, 363, 369, 373, 380, 383, 391, 398, 401, 403, 412, 421, 420, 423, 426, 428, 434, 442, 447, 453]
```

2026-11-02 274 → 2026-12-05 453（+179）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7fc42e95ef33` · [字段定义](../../DATASET.md)*
