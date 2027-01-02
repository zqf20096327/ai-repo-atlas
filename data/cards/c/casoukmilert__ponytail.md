# casoukmilert/ponytail

⭐ 314 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/casoukmilert/ponytail) · [官网](https://casoukmilert.github.io/ponytail/) · 个人维护 · 中文 README

**让编码 Agent 按最小化原则写代码的提示词技能包**

Ponytail 以一条 SKILL.md 提示词为核心，让编码类 AI Agent 在写代码前先评估是否需要写、能删则删，减少代码量与 token 消耗；附带 20 个 Agent 插件清单，提供 /ponytail 强度调节、diff 审查、全仓库审计、shortcut 注释债务台账、量化战报、任务转 GitHub PR 等命令。安装方式为 Claude Code 插件市场命令，或复制 AGENTS.md / SKILL.md 到项目。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 SKILL.md 提示词，可装入多种编码 Agent
- 7 个斜杠命令：强度调节、diff 审查、仓库审计、债务台账、量化战报、任务转 PR
- 附带 Claude Code / Codex / Cursor / Gemini / OpenCode 等 20 个 Agent 的插件清单

## 适用场景

- 让编码 Agent 写更少的代码、消耗更少的 token
- 按资深开发标准审查当前 diff 或整个仓库
- 把 issue 或文本任务转成 GitHub PR 并审查

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Makes your AI agent think like the laziest senior dev in the room.** — 一句话：最好的代码是你没写的代码。一个 `SKILL.md` 提示词 + 20 个 A
> L14: Ponytail 是**一条提示词**（`skills/ponytail/SKILL.md`）：让 AI Agent 在写代码前先停下来问「这真的需要写吗」，

## 星数曲线

```mermaid
xychart-beta
    title "casoukmilert/ponytail 星数(近 8 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 210 --> 324
    line [219, 220, 315, 314, 312, 313, 314, 314]
```

2026-12-23 219 → 2027-01-02 314（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a9386d28c19d` · [字段定义](../../DATASET.md)*
