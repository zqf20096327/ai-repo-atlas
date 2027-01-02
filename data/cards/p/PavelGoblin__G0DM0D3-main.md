# PavelGoblin/G0DM0D3-main

⭐ 13 · TypeScript · AGPL-3.0 · 推送 2026-07-03 · [GitHub](https://github.com/PavelGoblin/G0DM0D3-main) · [官网](https://pavelgoblin.github.io/G0DM0D3-main/) · 个人维护

**面向红队与认知研究的多模型聊天界面**

单文件 HTML 的多模型聊天界面，通过 OpenRouter 接入 50+ 模型；核心机制包括 GODMODE CLASSIC（5 组提示+模型并行竞速取最优）、ULTRAPLINIAN（5 档 10-51 模型的并行对比评分引擎）、Parseltongue（33 种输入扰动技术用于红队测试）、AutoTune（上下文自适应采样参数与 EMA 反馈学习）和 STM 输出归一化模块。定位为红队测试、认知研究与去约束 AI 交互工具。无需构建步骤，支持任意静态托管；API key 仅存于浏览器 localStorage。AGPL-3.0 许可，企业使用需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GODMODE CLASSIC：5 组模型+提示组合并行竞速选最优响应
- ULTRAPLINIAN：5 档（10-51 模型）多模型并行对比评分引擎
- Parseltongue：33 种输入扰动技术、3 档强度的红队测试引擎
- AutoTune：EMA 学习的上下文自适应采样参数引擎

## 适用场景

- 对多个 LLM 做红队测试与鲁棒性研究
- 同一提问并行查询多个模型并对比评分结果
- 自托管一个无需登录、数据留在本地的聊天界面

## 场景标签

`聊天机器人` `提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L10: G0DM0D3 is a fully open-source, privacy-respecting, multi-model chat interface that pushes the limits of the post-t
> L18: - 🧠 **50+ Models** — Claude, GPT-5, Gemini, Grok, Mistral, LLaMA, DeepSeek, Qwen & more via OpenRouter
> L147: - **API Gateway**: OpenRouter (multi-model routing)

## 星数曲线

```mermaid
xychart-beta
    title "PavelGoblin/G0DM0D3-main 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 14
    line [10, 13, 13]
```

2026-12-30 10 → 2027-01-02 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `79df55771c89` · [字段定义](../../DATASET.md)*
