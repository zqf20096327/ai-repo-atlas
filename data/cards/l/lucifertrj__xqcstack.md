# lucifertrj/xqcstack

⭐ 76 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/lucifertrj/xqcstack) · 个人维护

**为编程 Agent 提供 xQc 风格提示词技能包的插件仓库**

一组 Agent Skills，收集自 xQc 直播中的 vibe coding 提示风格，面向 Claude Code、Codex、Antigravity、Grok Build 等编程 Agent 安装使用。包含 9 个技能：swarm 将任务拆分给并行子代理、cook-mode 构建循环、narrate-it 游玩测试循环、good-cop-bad-cop 评审循环、translator 提示词翻译、aura-check 输出审计、game-glossary 游戏开发参考等，各自绑定触发短语或斜杠命令。提供各 Agent 的插件市场安装命令、skills CLI 安装方式与手动复制目录的替代路径，并附带离线校验脚本与通过 claude -p 运行的评测脚本。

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

- 9 个技能，各有触发短语与斜杠命令两种调用方式
- 支持 Claude Code、Codex、Antigravity、Grok Build 等多种编程 Agent 安装
- 提供 skills CLI 一条命令安装到 Cursor、Copilot、Gemini CLI 等更多 Agent
- 附带 validate_skills.py 离线校验与 run_evals.py 触发评测脚本

## 适用场景

- 让编程 Agent 按 swarm/cook 等工作流拆分和执行编码任务
- 给 Claude Code 或 Codex 安装一套现成的提示词技能
- 校验和评测自己的 agent skills 仓库结构

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Prompt like XQC.** Agent skills taken from xQc's vibe-coding streams, where he builds Roblox games by shouting at 
> L9: ## Skills
> L62: One command with the `skills` CLI. It works with Cursor, Codex, Copilot, Gemini CLI, opencode and more. Add `-g` to

## 星数曲线

```mermaid
xychart-beta
    title "lucifertrj/xqcstack 星数(近 16 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 13 --> 81
    line [18, 20, 29, 40, 44, 47, 49, 52, 54, 57, 58, 59, 62, 74, 76, 76]
```

2026-12-16 18 → 2027-01-01 76（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `688571ccd073` · [字段定义](../../DATASET.md)*
