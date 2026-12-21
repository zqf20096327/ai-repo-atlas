# ivanfioravanti/hybrid-ai-showdown

⭐ 6 · HTML · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ivanfioravanti/hybrid-ai-showdown) · [官网](https://ivanfioravanti.github.io/hybrid-ai-showdown/) · 个人维护

**本地与前沿模型混合 AI 的基准对比与解谜游戏**

一个零依赖的可移植基准与演示项目：用 15 关战术解谜游戏 PRISM VAULT 对比 Local-Only（本地模型同时担任编排者与工作者）与 Hybrid（前沿编码 Agent 编排同一本地模型）两条流水线，另含 Frontier-Only 基线。每次 LLM 调用计入 JSONL 账本，分别统计本地与前沿 token、tok/s 与估算云成本；结果由确定性 BFS 求解器与 50-bot 反作弊校验器客观评分。附可玩游戏页面与并排 token 成本仪表盘，可在任意 OpenAI 兼容本地服务器上复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Local-Only / Hybrid / Frontier-Only 三轨 9 次运行的完整对比矩阵
- 每次 LLM 调用计入 JSONL，本地与前沿 token 分账并估算云成本
- 确定性 BFS 求解器与 50-bot 反作弊校验器客观评分
- 支持任意 OpenAI 兼容本地服务器（Ollama、LM Studio、llama.cpp、vLLM 等）

## 适用场景

- 在自己的机器上复现本地与混合 AI 的 token 消耗与成本对比
- 游玩生成的 15 关解谜游戏并观看 AI 解法回放
- 用仪表盘逐轮检查前沿模型调用的 token 数与美元成本

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: This repository is a **portable, zero-dependency benchmark & playable showcase** comparing:
> L11: Every single LLM call is metered to JSONL with **separate Local vs. Frontier token accounting** (`uncached_input`, 
> L52: Works with any OpenAI-compatible local server (**Ollama**, **LM Studio**, **mlx-lm**, **llama.cpp**, **vLLM**, **SG

## 星数曲线

```mermaid
xychart-beta
    title "ivanfioravanti/hybrid-ai-showdown 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-14 4 → 2026-12-21 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `efec62f88cb4` · [字段定义](../../DATASET.md)*
