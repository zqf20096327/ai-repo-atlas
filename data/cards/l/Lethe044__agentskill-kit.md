# Lethe044/agentskill-kit

⭐ 54 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/Lethe044/agentskill-kit) · [官网](https://lethe044.github.io/agentskill-kit/) · 个人维护

**给 agent 技能做 lint/安全扫描/测试与跨工具导出的 CLI**

命令行工具包，面向 SKILL.md 格式的 agent 技能：提供 lint（结构检查）、安全扫描（提示注入、隐藏 unicode、密钥、危险命令）、隔离运行技能自带测试、评分门禁、从任务描述生成新技能（forge）、从 shell 历史挖掘技能、导出到多个编码 agent，以及带校验和的静态注册表。forge 循环由代码控制而非依赖工具调用，可用本地免费模型；无运行时依赖，需 Python 3.9+。扫描器为启发式过滤，测试环境非沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- lint/scan/test/score 四类质量门禁，score 由真实检查而非模型判断决定
- forge 由代码控制循环，支持 Ollama/LM Studio 本地模型与 Groq/Gemini/OpenRouter 免费额度
- 一键导出到 Claude Code、Cursor、Codex、Gemini CLI 等 9 个目标，managed block 可重复替换
- 自带 27 个通过全部检查的入门技能，注册表下载经校验和验证

## 适用场景

- 安装社区技能前先做安全扫描和测试
- 用本地免费模型从任务描述批量生成技能
- 同一份技能同步维护到多个编码 agent
- 在 CI 中对技能仓库跑 lint 和扫描门禁

## 场景标签

`提示工程` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L8: **agentskill-kit** is a command line toolkit for agent skills, the `SKILL.md` folders that coding agents such as
> L83: |`askit forge`|Generate a skill with a model, verify it and refine it until it passes|

## 星数曲线

```mermaid
xychart-beta
    title "Lethe044/agentskill-kit 星数(近 8 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 47 --> 55
    line [48, 49, 50, 51, 52, 53, 54, 54]
```

2026-10-31 48 → 2026-12-05 54（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `0781ccb0d04f` · [字段定义](../../DATASET.md)*
