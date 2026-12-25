# gangtao/AgentPitch

⭐ 30 · HTML · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/gangtao/AgentPitch) · [官网](https://gangtao.github.io/AgentPitch/) · 个人维护

**面向球迷与策略爱好者的 LLM 驱动足球模拟平台**

一个足球比赛模拟系统：场上每名球员的行为由 `decide()` 策略回调驱动，策略可由 LLM 自动生成（Python/JavaScript/Rust），赛后通过 Post-Match Evolution Pipeline 将比赛日志回喂 LLM 以迭代改进策略。生成代码在 RestrictedPython/QuickJS/Wasmtime 沙箱中执行。提供 2D/3D 浏览器观赛界面、杯赛/联赛/竞技场等赛制，比赛可用种子复现，并可导出为单文件 HTML 回放。无 LLM key 时可用内置 baseline 策略运行。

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

- LLM 生成策略代码并在语言级沙箱中按 tick 执行
- 赛后进化管线：将比赛日志回喂 LLM 迭代策略
- 支持 OpenAI/Anthropic/Gemini/DeepSeek/OpenRouter 及本地 Ollama
- 比赛可复现（相同种子/策略/配置得相同结果），可导出单文件 HTML 回放

## 适用场景

- 为自己设计的球队策略与其他策略进行对抗比赛
- 观察 LLM 生成并逐场进化的比赛策略表现
- 组织和运行杯赛、联赛等锦标赛并回放比赛

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L8: An LLM-powered soccer simulation where every player on the field is an AI agent. Each player's decision logic is gen
> L35: Each player runs a `decide(game_state, player_state, history)` callback that you or an LLM writes in Python, JavaSc

## 星数曲线

```mermaid
xychart-beta
    title "gangtao/AgentPitch 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-25"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-26 29 → 2026-12-25 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `8da85f98ffc6` · [字段定义](../../DATASET.md)*
