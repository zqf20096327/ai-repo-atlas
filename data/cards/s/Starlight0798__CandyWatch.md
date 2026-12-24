# Starlight0798/CandyWatch

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Starlight0798/CandyWatch) · [官网](https://starlight0798.github.io/CandyWatch/) · 个人维护 · 中文 README

**自托管 LLM 降智监控：定时同题对比各中转线路质量**

自托管监控工具，将同一模型 ID 放到不同中转线路，按固定间隔发送一道本地生成的中文糖果推理题，用独立求解器验算标准答案并本地判分，区分答错、格式错误与请求失败，通过钉钉、Telegram、Bark 或 Webhook 告警。支持 OpenAI Chat Completions、Responses、Anthropic Messages 和 Gemini 协议，含渠道诊断、上下文 Token 分析与公开看板。Go + React + SQLite 实现，实际探测消耗上游 API 额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每轮生成 Candy V2 糖果题，本地求解器验算标准答案并判分，无需裁判模型
- 同题对比多条中转线路，时间轴定位线路从何时开始答错
- 渠道诊断用 3 轮 × 5 种组合对比协议、流式开关和推理强度
- 支持公开看板分享、费用分析与上下文 Token 差值检测

## 适用场景

- 怀疑中转站线路降智或模型被偷换时做多线路同题对照
- 区分模型答错、接口请求失败与协议兼容性问题
- 向团队发布多线路模型质量的公开状态页

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: **CandyWatch 糖果哨兵** 是一款可自托管的 AI 降智监控工具。把同一个模型 ID 放到不同中转站，每两分钟测一次，就能看到**哪条线路从什么时候开始答错，同一轮其他线路答了什么**。
> L36: - **本地判分**：独立求解器验算标准答案，分别统计答错、格式错误和请求失败，省去裁判模型的费用。
> L85: 支持 **OpenAI Chat Completions、Responses、Anthropic Messages 和 Gemini**，均可开启 SSE 流式探测。单个 Go 进程调度任务并提供中英文 React 控制台，SQL

## 星数曲线

```mermaid
xychart-beta
    title "Starlight0798/CandyWatch 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-20 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `55e77a6676d8` · [字段定义](../../DATASET.md)*
