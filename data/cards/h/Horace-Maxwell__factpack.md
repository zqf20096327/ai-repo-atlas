# Horace-Maxwell/factpack

⭐ 196 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Horace-Maxwell/factpack) · [官网](https://horace-maxwell.github.io/factpack/) · 个人维护 · 中文 README

**自托管每日新闻简报代理：夜间读源，早晨送达带核验的简报**

自托管新闻简报代理：夜间读取约 400 个默认启用的来源（共 627 个编目，覆盖新闻、AI 实验室、Hacker News、GitHub、arXiv、市场），经 LLM 分诊与主编筛选后生成一份带来源链接的简报，投递到 Discord、Telegram 或 WhatsApp。确定性代码强制执行配额、去重与多样性；事实守卫按数值、单位、币种核验句子中的数字、名称与引语，不匹配即裁剪，并对模型输出剥离标记以对抗提示注入。运行于 Python 3.12+ 或 Docker，支持简体中文/英文输出，提供 Agent Skill 供 Claude Code 等代理调用核查步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性事实守卫：按数值/单位/币种核验数字、名称、引语并剥离标记
- 627 个来源编目，死源自动禁用、新来源自动提议
- 冻结输入的可复放评测：召回、句子审计与盲 A/B
- Agent Skill 支持 Claude Code、Codex、Cursor 等 50+ 宿主

## 适用场景

- 每天早晨在聊天频道收到一份可核验来源的新闻简报
- 发布前核查 AI 摘要与草稿中的数字、名称、引语
- 给代理流程加一道事实核查步骤
- 回放历史冻结输入以衡量提示词或模型改动的影响

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L29: FactPack is a self-hosted briefing agent that reads ~400 sources overnight across news, AI labs, Hacker News, GitHu
> L82:  🛡️ Deterministic fact guards Checks numbers by value, unit and currency, names and quotes against the sources, and

## 星数曲线

```mermaid
xychart-beta
    title "Horace-Maxwell/factpack 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1 --> 213
    line [18, 37, 56, 71, 94, 117, 123, 132, 149, 164, 186, 196]
```

2026-12-04 18 → 2026-12-17 196（+178）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `dce1d6cdfc51` · [字段定义](../../DATASET.md)*
