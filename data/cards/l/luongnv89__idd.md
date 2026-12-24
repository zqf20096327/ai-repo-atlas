# luongnv89/idd

⭐ 19 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/luongnv89/idd) · [官网](http://luongnv.com/idd/) · 个人维护

**把 GitHub Issue 结构化为可执行工单的 8 个 agent 技能集**

IDD Stack 是一组面向 AI 编码代理的技能包（SKILL.md 格式），覆盖 issue 创建、分析、分诊、解决、PR 审查与自动循环（triage→resolve→review→merge）共 8 个命令。核心机制：将非结构化 GitHub issue 转为带类型、验收标准的自包含工单，提交与 PR 标题回链原始意图；依赖图与优先级排序用于 backlog 分诊；`/auto-pilot` 默认 balanced 合并模式，每 PR 最多三轮 review-fix 循环，脚本预处理（lint/format/test 自动修复）先于 LLM 调用。附带纯 Python 标准库实现的 `idd-lint` CI 检查工具，无需 LLM 与网络。以 MIT 许可发布，通过 asm 或手动复制安装，Claude Code/Codex CLI/Gemini CLI 等代理可直接加载。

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

- 8 个技能覆盖 issue 创建→分析→分诊→解决→PR 审查→auto-pilot 全流程
- issue 转为带验收标准的结构化工单，commit/PR 回链原始意图
- `/auto-pilot` 依赖感知合并门（Depends on/Blocked by）与 balanced 默认合并模式
- `idd-lint` 仅用 Python 标准库，无 LLM、无网络、退出码适配 CI

## 适用场景

- 让 AI 代理接手带完整上下文与验收标准的 GitHub issue 并交付 PR
- 对积压 issue 做依赖排序、过期检测与已修复识别
- 在 CI 中校验分支名与 commit 是否符合 IDD 规范
- 用 `/auto-pilot` 自动循环处理整个 issue backlog

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: **IDD Stack** is eight public skills that plan, structure, analyze, triage, resolve, review, and self-check GitHub 
> L124: IDD is a methodology, not a vendor lock-in. The structured issue format is plain GitHub markdown — any tool that r
> L135: All tracker access is concentrated behind one **platform driver** document — `docs/platform-github.md`, the operat

## 星数曲线

```mermaid
xychart-beta
    title "luongnv89/idd 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-11-25 15 → 2026-12-24 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bbd9b647f683` · [字段定义](../../DATASET.md)*
