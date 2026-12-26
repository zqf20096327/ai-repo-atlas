# 51bodila/all-uncensored-ai

⭐ 8,667 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/51bodila/all-uncensored-ai) · [官网](https://0xcodila.com/uncensored-ai/) · 个人维护

**一条命令为本机选型、安装并调优 Ollama 本地模型**

一个 Python CLI 工具（uai），读取 GPU、RAM、磁盘与 VRAM，从数百个带排名的模型（含去审查版本与原版）中挑选适配本机的模型，自动安装 Ollama 与模型、按可用内存设置 8K–64K 上下文并测速。提供 uai test（20 个常被拒答的问题）、uai compare、uai code（通过 ollama launch 接入 Claude Code/Codex/OpenCode）、手机端 PocketPal AI 指引与 GrokBot 桥接。MIT 许可，设置完成后离线运行；Mac、Linux 与手机端速度尚未实测。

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

- 按硬件预算自动选型并给出 uncensored 与原版模型对比及 UGI/NatInt 评分
- 安装 Ollama 与模型，按可用内存构建 8K–64K 上下文的 my-ai
- uai test 用 20 个问题检验模型拒答情况，uai compare 并排对比两个模型
- 支持 --json/--profile 等机器可读与硬件模拟参数，手机端提供 PocketPal AI 步骤

## 适用场景

- 在自己的电脑或手机上搭建离线、私有的本地 LLM
- 根据显存和内存找到能跑得动的模型与量化版本
- 把本地模型接入 Claude Code、Codex 等编码代理使用

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L11: Cloud AIs refuse or hedge on plenty of harmless questions, and every chat goes to their servers. Choosing a local u
> L68: 3. It installs Ollama and the model, tunes it, tests the speed, and you chat in the terminal (`ollama run my-ai`) o
> L94: |`uai code [claude\|codex\|opencode]`|Runs Claude Code, Codex or OpenCode on your local model through `ollama launc

## 星数曲线

```mermaid
xychart-beta
    title "51bodila/all-uncensored-ai 星数(近 15 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1854 --> 9286
    line [2473, 5288, 5912, 6354, 6839, 7045, 7357, 7899, 8118, 8235, 8347, 8416, 8511, 8598, 8667]
```

2026-12-12 2,473 → 2026-12-26 8,667（+6,194）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `40e3ce2996a1` · [字段定义](../../DATASET.md)*
