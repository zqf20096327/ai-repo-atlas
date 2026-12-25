# lucifertrj/xqcstack

⭐ 57 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/lucifertrj/xqcstack) · 个人维护

**给编码 Agent 安装 xQc 风格提示词技能包（7 个技能）**

从 xQc 的 vibe-coding 直播中提炼的 Agent Skills 集合，包含 swarm（任务拆分为并行子代理并合并报告）、cook-mode（构建循环）、narrate-it、good-cop-bad-cop（评审循环）、translator（混乱提示词转写）等 7 个技能。支持通过 Claude Code、Codex、Antigravity、Grok Build 的插件机制安装，或用 skills CLI / git clone 手动复制到各 Agent 的 skills 目录。触发方式为口令匹配或按名称调用，附带验证脚本与触发评测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个技能：swarm、ultra mode、cook mode、narrate-it、good-cop-bad-cop、translator 等
- 支持 Claude Code/Codex/Antigravity/Grok Build 插件安装及 skills CLI 通用安装
- 口令触发（如 "swarm it"、"let me cook"）或按名称调用
- 附带 validate_skills.py 验证与 run_evals.py 触发评测脚本

## 适用场景

- 让 Claude Code 等编码 Agent 以并行子代理方式拆分执行大型任务
- 给自己的混乱提示词做领域化改写
- 在编码流程中加入构建循环与评审循环的固定套路

## 场景标签

`多智能体` `提示工程` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Prompt like XQC.** Agent skills taken from xQc's vibe-coding streams, where he builds Roblox games by shouting at 
> L9: ## Skills
> L13: |`swarm`|Swarm|Split one task into pieces, give each piece its own parallel subagent, merge into one report.|"swarm

## 星数曲线

```mermaid
xychart-beta
    title "lucifertrj/xqcstack 星数(近 10 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 15 --> 60
    line [18, 20, 29, 40, 44, 47, 49, 52, 54, 57]
```

2026-12-16 18 → 2026-12-25 57（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7b68e01c6df5` · [字段定义](../../DATASET.md)*
