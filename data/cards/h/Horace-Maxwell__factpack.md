# Horace-Maxwell/factpack

⭐ 277 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Horace-Maxwell/factpack) · [官网](https://horace-maxwell.github.io/factpack/) · 个人维护 · 中文 README

**自托管每日新闻简报 agent：按主题生成带来源核验的短报**

自托管简报 agent：用户选择板块、国家或自定义主题，系统从 808 个编目源读取，每天产出一份英文或中文短版；每句事实句附来源链接，数字、人名、引文与来源不符的句子会被删除。模型负责选稿与写作，配额、去重、多样性由确定性代码强制执行；另提供 CLI（factpack check）与 Python 函数，可核验任意文本并输出 JSON 与退出码，可经 Claude Code、Codex 等 Agent Skill 宿主调用，或经 Discord/Telegram/WhatsApp 投递。发布基线：未支持事实句 4.9%，目标 ≤2%.

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性事实守卫：按数值、单位、币种核对数字，核对姓名与逐字引文
- 文章文本作为数据传入并剥离标记，对抗 prompt injection
- 冻结输入的可复放评测：召回率、句子审计与盲 A/B
- Agent Skill 单文件支持 Claude Code、Codex 等 50+ 宿主

## 适用场景

- 每天早晨在自己选的主题上收到一份带来源链接的短简报
- 发布前核验 AI 摘要中数字、人名、引文是否有出处
- 给自己的 agent 加一道事实核查步骤
- 用历史冻结输入重放并评分 prompt 或模型改动

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L30: FactPack is a self-hosted briefing agent. You choose what your brief is about: the world, your country, science, sp
> L66: |**Selection**|one prompt|LLM triage → LLM editor-in-chief → quotas, diversity and dedup enforced in code|
> L86:  🛡️ Deterministic fact guards Checks numbers by value, unit and currency, names and quotes against the sources, and

## 星数曲线

```mermaid
xychart-beta
    title "Horace-Maxwell/factpack 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 302
    line [18, 37, 56, 71, 94, 117, 123, 132, 149, 164, 186, 196, 219, 235, 246, 260, 275, 276, 277, 277]
```

2026-12-04 18 → 2026-12-26 277（+259）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b64e3bb7efeb` · [字段定义](../../DATASET.md)*
