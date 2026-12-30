# gangtao/AgentPitch

⭐ 30 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/gangtao/AgentPitch) · [官网](https://gangtao.github.io/AgentPitch/) · 个人维护

**给足球爱好者与开发者的 LLM 驱动多智能体足球模拟平台**

一个足球模拟平台：场上每名球员作为独立 agent，按队伍的 decide() 回调函数决策，回调由用户手写或由 LLM 生成，支持 Python、JavaScript、Rust 三种语言并在语言专属沙箱内运行。平台包含 tick 物理引擎、越位/犯规等比赛规则、2D/3D 浏览器观赛器、杯赛/联赛/竞技场等赛制，以及以 .pitchpack 文件导入俱乐部或整联赛的战术包机制。设计阶段可接入 LLM，运行阶段不调用 LLM，同种子同策略结果可复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每名球员是独立 AI agent，按 per-tick 执行 decide() 回调
- 策略可用 Python/JavaScript/Rust 编写，运行在 RestrictedPython/QuickJS/Wasmtime 沙箱
- 支持 OpenAI、Anthropic、Gemini、DeepSeek、OpenRouter 及本地 Ollama 生成策略
- 比赛可导出为单文件 HTML 分享，且不包含战术内容

## 适用场景

- 用 LLM 为自建球队生成战术策略并观看比赛验证
- 组织杯赛或联赛对比不同战术代码的效果
- 把一场比赛打包成单 HTML 文件分享给他人观看

## 场景标签

`多智能体` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L8: An LLM-powered soccer simulation where every player on the field is an AI agent. You or a large language model write
> L63: - **Design time.** You build a team and write its strategy, by hand or with an LLM, in Python, JavaScript, or Rust.
> L64: - **Run time.** In a match, series, cup, or league, teams play their strategies. No LLM is called and no strategy c

## 星数曲线

```mermaid
xychart-beta
    title "gangtao/AgentPitch 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-30"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-12-01 29 → 2026-12-30 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1d7fa05790ae` · [字段定义](../../DATASET.md)*
