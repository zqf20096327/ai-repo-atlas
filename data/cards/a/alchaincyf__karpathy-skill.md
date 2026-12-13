# alchaincyf/karpathy-skill

⭐ 342 · MIT · 推送 2026-12-08 · [GitHub](https://github.com/alchaincyf/karpathy-skill) · [官网](https://www.huasheng.ai/skills/karpathy-skill/) · 个人维护

**给 AI agent 安装 Karpathy 视角的可运行思维框架 skill**

基于 Agent Skills 协议的技能包，内容从 Karpathy 的 20+ 篇博文、16 段访谈、100+ 条 X 帖子和 GitHub 项目调研中提炼，包含 6 个心智模型、8 条决策启发式与表达 DNA，用于让兼容 runtime 的 agent 以 Karpathy 的认知框架分析用户问题。README 声明为非官方项目、未获本人授权，示例均为 AI 生成。安装走 npx skills 通用 CLI 或手动放置到各 runtime 的 skills 目录，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提炼 6 个心智模型与 8 条决策启发式的 SKILL.md
- 兼容 Claude Code、Codex、Cursor 等 50+ skills-compatible runtime
- 附带 6 个调研文件（1457 行）在 references/research/ 目录
- 支持手动粘贴 SKILL.md 内容到不支持自动加载的对话中

## 适用场景

- 让 Claude Code 等 agent 用 Karpathy 视角评估 AI 产品或技术决策
- 在对话中切换到 Karpathy 人格讨论学习方法或 vibe coding
- 作为参考资料阅读其心智模型与决策启发式

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Andrej Karpathy的认知操作系统。不是语录合集，是可运行的思维框架。**
> L59: 本 skill 基于开放的 Agent Skills 协议，可在任何 skills-compatible 的 AI agent runtime 中运行（Claude Code、Codex、Cursor、OpenClaw、Herme
> L93: 装好后，告诉你的 agent：

## 星数曲线

```mermaid
xychart-beta
    title "alchaincyf/karpathy-skill 星数(近 14 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13"]
    y-axis "stars" 326 --> 343
    line [327, 328, 329, 330, 331, 332, 333, 334, 335, 336, 334, 337, 341, 342]
```

2026-11-14 327 → 2026-12-13 342（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `6519f1d93560` · [字段定义](../../DATASET.md)*
