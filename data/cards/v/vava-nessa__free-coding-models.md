# vava-nessa/free-coding-models

⭐ 3,011 · HTML · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/vava-nessa/free-coding-models) · [官网](https://freecodingmodels.vercel.app) · 个人维护 · 中文 README

**帮开发者在 CLI 中实时测速并安装 188 个免费编程模型**

一个 npm 分发的终端工具：并行探测 21 个供应商、189 个免费编程模型，实时展示延迟与稳定性评分（结合 p95 延迟、抖动、尖峰率与在线率），并按 SWE-bench Verified 分层。选定模型后直接写入编码工具配置并启动，支持 TUI、Web Dashboard、本地 OpenAI 兼容路由守护进程（含故障转移与熔断）及 OpenCode/Pi 插件。需 Node.js 18+，运行需在供应商注册获取 API key。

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

- 并行 ping 189 个模型并计算实时 Stability Score (0-100)
- 选定模型一键写入 OpenCode/Aider/Cline 等工具配置并启动
- 本地 OpenAI 兼容 Smart Model Router 守护进程，含熔断与自动故障转移
- 支持通过 customProviders 接入任意 OpenAI 兼容端点（Ollama/vLLM/LM Studio）

## 适用场景

- 在众多免费编程模型中实时找出当前最快且稳定的一个
- 把选中的模型直接配置进 Aider/Cline/Goose 等编码工具
- 用本地路由端点为编码工具提供自动故障转移
- 将自有私有网关或本地模型纳入统一测速与路由

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Live latency, stability and verdicts for 188 models from 21 providers, then install the one you pick straight into 
> L30: Once you pick a model, FCM writes it directly into your coding tool's config and opens the tool, so you go from *"w
> L107: ### 🧩 Your own providers (Ollama, LM Studio, vLLM, private gateways)

## 星数曲线

```mermaid
xychart-beta
    title "vava-nessa/free-coding-models 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2940 --> 3017
    line [2946, 2950, 2954, 2956, 2955, 2958, 2962, 2968, 2971, 2972, 2976, 2984, 2989, 2992, 2997, 3000, 3001, 3002, 3004, 3006, 3007, 3011, 3011]
```

2026-11-25 2,946 → 2026-12-24 3,011（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e95d731e8b49` · [字段定义](../../DATASET.md)*
