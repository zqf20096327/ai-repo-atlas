# madlopt/ai_skills_and_commands

⭐ 5 · Python · 推送 2026-12-04 · [GitHub](https://github.com/madlopt/ai_skills_and_commands) · 个人维护

**给 Claude Code/Codex/Gemini 用户的七个长周期任务命令**

一组放在项目内的七个斜杠命令与工作流文档，帮助编码 agent 跨会话保持上下文一致：自动交接（/mad-next）、任务续接（/mad-resume）、多会话看板协调（/mad-ceo）、证据优先调查（/mad-investigate）、自选测试计划（/mad-verify）、三模型交叉质询（/mad-council，无 API key、跑在订阅计划上）、worktree 清理（/mad-cleanup）。通过 git clone 加 install.sh 安装到项目，需要 Python 3.11+、Git、jq，仅支持 Linux/macOS，Windows 不直接支持。README 注明真实 council、真实交接与活跃看板尚未在通用化副本上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 七个命令覆盖交接、续接、协调、调查、验证、三模型 council、清理
- 自动交接：本地测量上下文余量，满前保存任务并开新会话接续
- /mad-council 让 Claude/Codex/Gemini 分别作答并交叉核查，无需 API key
- /mad-ceo 本地脚本看板集中管理所有会话，看板监控不消耗 token

## 适用场景

- 跨多个聊天会话持续推进同一个开发任务
- 多个 agent 会话并行时从一个聊天统一调度
- 对疑难问题做证据优先的根因调查
- 为小改动选择快速检查而非全量测试

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L93: skills/            the seven commands (SKILL.md each), for .claude/skills and .agents/skills
> L107: - The programs you want to use, logged in on their subscription plans: `claude` (Claude Code), `codex`, `agy`
> L27: |One model is confidently wrong about a hard question|`/mad-council`|Claude, Codex and Gemini answer the same quest

## 星数曲线

```mermaid
xychart-beta
    title "madlopt/ai_skills_and_commands 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-19", "2026-12-22"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-13 4 → 2026-12-22 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `540af74e1dca` · [字段定义](../../DATASET.md)*
