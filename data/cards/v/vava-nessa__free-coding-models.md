# vava-nessa/free-coding-models

⭐ 2,976 · HTML · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/vava-nessa/free-coding-models) · [官网](https://freecodingmodels.vercel.app) · 个人维护 · 中文 README

**面向开发者：实时测速 188 个免费编码模型并一键写入编码工具**

一个 Node.js CLI 工具（含 TUI、Web Dashboard、本地路由守护进程三种形态），对来自 21 个 provider 的 188 个免费/免费额度编码模型并行 ping，计算结合 p95 延迟、抖动、尖峰率与在线率的 Stability Score（0-100），并基于 SWE-bench Verified 给出 tier 分级。选定模型后直接写入目标编码工具（OpenCode、Goose、Aider、Cline 等 20+ 种）的配置并启动。支持自定义 OpenAI 兼容端点（Ollama、LM Studio、vLLM），Smart Router 提供自动故障转移的本地 OpenAI 兼容端点。需各 provider 的免费 API key；健康探测会消耗 provider 配额。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 21 provider / 188 模型并行延迟探测与 Stability Score 评分
- 一键将所选模型写入 20+ 种编码工具配置并启动
- 本地 OpenAI 兼容 Smart Router，带熔断与自动故障转移
- 支持 customProviders 添加任意 OpenAI 兼容端点（Ollama/LM Studio/vLLM）

## 适用场景

- 实时找出当前延迟最低/最稳定的免费编码模型
- 无需付费即可为本地编码 Agent 配置可用模型
- 通过本地路由端点实现多模型自动切换兜底

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Live latency, stability and verdicts for 188 models from 21 providers, then install the one you pick straight into 
> L26: There is a large catalog of free and free-limited coding models (**21 providers / 188 live models**, generated from
> L157: A local OpenAI-compatible daemon: point any coding tool at `http://localhost:19280/v1` with model `fcm` (key `fcm-

## 星数曲线

```mermaid
xychart-beta
    title "vava-nessa/free-coding-models 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2871 --> 2981
    line [2880, 2891, 2888, 2896, 2912, 2919, 2925, 2927, 2932, 2934, 2939, 2943, 2945, 2946, 2950, 2954, 2956, 2955, 2958, 2962, 2968, 2971, 2972, 2972]
```

2026-11-08 2,880 → 2026-12-08 2,972（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `48565813a608` · [字段定义](../../DATASET.md)*
