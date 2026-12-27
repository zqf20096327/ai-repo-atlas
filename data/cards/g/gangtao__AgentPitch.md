# gangtao/AgentPitch

⭐ 30 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/gangtao/AgentPitch) · [官网](https://gangtao.github.io/AgentPitch/) · 个人维护

**LLM 足球模拟：场上每个球员都是 AI agent**

一个用 LLM 驱动的足球模拟平台：每队通过一个 decide() 策略函数（Python/JavaScript/Rust）控制球员，LLM 或用户编写该策略，比赛时策略在语言专属沙箱中逐 tick 执行，不再调用 LLM。内置 3D 物理、真实规则（越位、犯规、伤停补时等）、浏览器 2D/3D 观赛器与赛事体系（单场、杯赛、联赛）。相同种子与配置可复现比赛。生成策略需配置 LLM API key，也可使用内置 baseline 策略免 key 运行。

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

- 每队一个 decide() 策略函数，支持 Python/JS/Rust 三语言沙箱
- 运行时不调用 LLM，同种子同策略结果可复现
- 浏览器 2D/3D 观赛器，比赛可导出为单个 HTML 文件
- 支持单场、arena 系列、杯赛、联赛等赛事形式

## 适用场景

- 让 LLM 生成战术代码并模拟两队对抗
- 设计并调校自己的球队策略参加杯赛/联赛
- 将比赛录像打包为单文件 HTML 分享回放

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L8: An LLM-powered soccer simulation where every player on the field is an AI agent. You or a large language model write
> L14: - **Strategies as code.** An LLM (or you) writes one `decide()` function per team in Python, JavaScript, or Rust. I
> L59: - To generate strategies: an API key for a supported LLM provider (OpenAI, Anthropic, Gemini, DeepSeek, OpenRouter)

## 星数曲线

```mermaid
xychart-beta
    title "gangtao/AgentPitch 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-16", "2026-12-27"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-28 29 → 2026-12-27 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `778bb66f4d1d` · [字段定义](../../DATASET.md)*
