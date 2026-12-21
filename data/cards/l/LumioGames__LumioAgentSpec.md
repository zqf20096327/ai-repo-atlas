# LumioGames/LumioAgentSpec

⭐ 18 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/LumioGames/LumioAgentSpec) · [官网](https://lumiogames.cn/studio/) · 组织维护 · 中文 README

**给多编码 agent 用户的 spec 驱动项目管理框架**

把项目管理从各个 coding agent 中抽离到一个统一框架：规则、知识、决策记录与任务进度存放于仓库内 .spec/ 目录，不依赖任何 agent 的记忆，切换 Claude Code/Codex/Cursor 等客户端时保持同一项目视图。Claude Code 获得完整自动化（规则注入、reviewer 子代理、/lumio:init 与 /lumio:lint 命令、pre-commit 守卫），其他兼容 Agent Plugins 标准的客户端读取 skills 与 AGENTS.md 入口指针。核心机制包括对抗式审查（写代码者不自审）、机器判定完成（closeout-gate 与 spec-lint）以及 ADR 追加式决策记录。Node 脚本零运行时依赖。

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

- 规则/知识/任务集中存放于仓库 .spec/ 目录，跨 agent 保持一致视图
- reviewer 子代理实现写者不自审的对抗式审查
- closeout-gate 与 spec-lint 以机器判定代替 agent 自述完成
- 六个方法论技能：brainstorming、writing-plans、TDD、调试等

## 适用场景

- 团队在 Claude Code、Codex、Cursor 之间切换而不丢失项目上下文
- 为多 agent 协作开发建立统一的规则与任务管理流程
- 以机器门禁（lint+测试）控制代码交付质量

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L39: **It takes project management away from the agent and gives it to one framework. The agent just does the work.**
> L43: 1. **Switch agents freely.** Rules, knowledge, decisions and task progress all live in a `.spec/` directory inside 
> L128: Plus: one review sub-agent (`reviewer`), two commands (`/lumio:init`, `/lumio:lint`), two hooks (inject rules, gua

## 星数曲线

```mermaid
xychart-beta
    title "LumioGames/LumioAgentSpec 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-21"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-04 15 → 2026-12-21 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `12db6f4b6b99` · [字段定义](../../DATASET.md)*
