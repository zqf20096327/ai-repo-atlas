# AnThophicous/NoriLaws

⭐ 10 · Markdown · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/AnThophicous/NoriLaws) · 个人维护

**教 AI agent 前端设计并按 32 条 UI/UX 法则自查界面的技能包**

以 Agent Skills 格式分发的 Markdown 技能文件夹，供 Claude Code、Codex、opencode 及任何支持该格式的 agent 加载。技能在生成前先以 10-15 个问题访谈用户形成简报，再按 15 个阶段从简报到最终批评逐步构建，每屏对照《现代 UI/UX 32 法则》检查，并提供 Calm/Expressive/OpenMindIsland 三种模式。无需安装依赖，git clone 后放入技能目录即可；可选的 concept engine 需 Node。面向用 AI 编码 agent 构建界面的开发者、设计师与小团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 构建前访谈用户并生成决策简报，按 15 个阶段逐级推进
- 每屏对照 32 条 UI/UX 法则进行渲染后检查与批评
- 兼容 Claude Code/Codex/opencode 等任何 Agent Skills 格式客户端
- 含 GSAP/Lenis、WebGL2 示例页与弱 GPU 降级策略

## 适用场景

- 让 AI agent 先访谈再生成落地页，避免模板化输出
- 为仪表盘或应用界面做逐阶段设计与自查
- 请 agent 阅读喜欢的站点截图，提取可借鉴的构图
- 对已有页面做不改动的陌生视角评审

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: **NoriLaws is an Agent Skill for AI front-end design: a Claude Code skill that also works in Codex, opencode and any
> L22: A skill is a folder an agent loads when a task matches. NoriLaws is Markdown prompts and example pages, with nothin
> L43: ## Install the skill for Claude Code, Codex and opencode

## 星数曲线

```mermaid
xychart-beta
    title "AnThophicous/NoriLaws 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-13", "2026-12-16", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 11
    line [7, 8, 9, 10, 10]
```

2026-12-09 7 → 2027-01-02 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2ee1c23e4618` · [字段定义](../../DATASET.md)*
