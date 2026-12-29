# lucifertrj/xqcstack

⭐ 62 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/lucifertrj/xqcstack) · 个人维护

**给编码 Agent 用的 xQc 风格提示词技能包（9 个）**

从 xQc 直播编程片段整理出的 Agent Skills 集合，共 9 个技能：并行子代理分发（swarm）、构建循环（cook-mode）、评审循环（good-cop-bad-cop）、提示词翻译、氛围审查、游戏开发术语参考等。以插件/技能包形式安装到 Claude Code、Codex、Antigravity、Grok Build 等编码代理，技能按触发词或命令调用，并附 Python 校验脚本与评测脚本。声明为粉丝项目，与 xQc 无关联，MIT 许可。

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

- 9 个 Agent Skills：并行子代理、构建循环、评审循环、提示词翻译等
- 支持 Claude Code / Codex / Antigravity / Grok Build 插件安装，另有 skills CLI 通用安装
- 提供 python3 校验脚本与基于 claude -p 的评测脚本（含免费离线检查）

## 适用场景

- 给编码代理安装多子代理并行协作的提示词流程
- 按直播梗触发词驱动编码代理的构建与评审循环
- 在 Cursor/Copilot/Gemini CLI 等代理中复用同一套技能文件夹

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Prompt like XQC.** Agent skills taken from xQc's vibe-coding streams, where he builds Roblox games by shouting at 
> L62: One command with the `skills` CLI. It works with Cursor, Codex, Copilot, Gemini CLI, opencode and more. Add `-g` to
> L82: |Agent|Plugin manifest|Skills folder (copy `skills/*` here)|

## 星数曲线

```mermaid
xychart-beta
    title "lucifertrj/xqcstack 星数(近 14 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 14 --> 66
    line [18, 20, 29, 40, 44, 47, 49, 52, 54, 57, 58, 59, 62, 62]
```

2026-12-16 18 → 2026-12-29 62（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d99215bb5f1b` · [字段定义](../../DATASET.md)*
