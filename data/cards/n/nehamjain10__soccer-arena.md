# nehamjain10/soccer-arena

⭐ 3 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/nehamjain10/soccer-arena) · [官网](https://nehamjain10.github.io/soccer-arena/) · 个人维护

**浏览器足球游戏 + LLM 智能体实时编码执教基准**

双形态项目：一是基于 three.js 与 Node 的浏览器足球游戏，支持键盘、手柄、触屏操作；二是基准测试，两个 LLM 智能体各执教一队 11 人制比赛，仅通过在计时中持续重写 JavaScript 'brain' 控制球队，每约 30 秒读取统计摘要，并在私有 Python 沙箱中分析追踪数据。基准使用冻结模拟，提供 eval 脚本、论文运行数据与分析，支持通过 OpenRouter 或 Anthropic API 接入任意模型评测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 智能体在 10 真实分钟内实时重写代码执教 90 分钟比赛
- 支持 OpenRouter 模型、Anthropic API 或自定义命令/HTTP 端点评测
- three.js 客户端 + 60 Hz 共享模拟（物理、规则、CPU AI）
- bench/ 目录含冻结模拟、eval 脚本与论文数据

## 适用场景

- 评测自己的模型或 agent 在限时编码任务中的表现
- 在浏览器里玩足球游戏
- 观看 AI-vs-AI 比赛回放

## 场景标签

`模型评测` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L36: **Evaluate your own model or agent** — any OpenRouter model, Claude via the Anthropic API, or your own code
> L52: bench/      the benchmark: frozen sim, eval scripts, paper runs, data, analysis, paper source

## 星数曲线

```mermaid
xychart-beta
    title "nehamjain10/soccer-arena 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `28e975a45c6f` · [字段定义](../../DATASET.md)*
