# Eas00000n/persona-loop

⭐ 138 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Eas00000n/persona-loop) · 个人维护 · 中文 README

**给 AI 角色运营者迭代人设的 agent skill：生成样本、盲审、改写循环**

以 agent skill 形式提供的角色人设迭代流程：用上线同款模型批量生成场景回复，由看不到人设的 reviewer agent 盲审，定位人设中引发问题的句子并改写，循环至过线或无进步。支持标准/轻量两种模式（240 或 120 条场景/轮），通过环境变量接入任意 OpenAI 兼容接口；脚本仅依赖 Python 标准库可独立运行。README 附带两次完整实测数据并明确标注 reviewer 为模型非真人、未测多模型多角色等限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 盲审机制：reviewer agent 不看人设，只判「像人吗、像她吗」
- 每轮含未见过的全新场景，防止只在调过的场景上变好
- 支持任意 OpenAI 兼容接口（DeepSeek/OpenAI/OpenRouter/本地 Ollama）
- 五个脚本仅依赖 Python 标准库，可脱离 agent 单独运行

## 适用场景

- 给跑在社交平台上的 AI 角色账号迭代人设
- 诊断现有人设「太 AI 味」的具体病句
- 为聊天机器人人设改动提供可复算的评审报告

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **把 AI 角色的人设调到「像个人在说话」的 agent skill，Claude Code、Codex 等都能用。** 中文 | English
> L7: 这个 skill 不帮你「写」人设。它用真正上线的那个模型跑几百条回复，让看不到人设的 reviewer agent 一条条盲审，再告诉你是人设里的哪一句话惹的祸。
> L57: 它会用到扮演角色的那个模型的 API（任何 OpenAI 兼容接口都行，DeepSeek、OpenAI、OpenRouter、本地 Ollama），用三个环境变量给它：`PERSONA_BASE_URL`、`PERSONA_MOD

## 星数曲线

```mermaid
xychart-beta
    title "Eas00000n/persona-loop 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 79 --> 81
    line [80, 80]
```

2026-12-07 80 → 2026-12-08 80（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `232cc5b8d02a` · [字段定义](../../DATASET.md)*
