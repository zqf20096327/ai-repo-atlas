# elsyegvirre/TokenPulse

⭐ 276 · MIT · 推送 2026-12-29 · [GitHub](https://github.com/elsyegvirre/TokenPulse) · 个人维护

**给 AI API 用户提供的系统托盘实时开销追踪与预算熔断工具**

以本地代理（localhost:4040）与系统托盘仪表盘形式运行：实时统计 OpenAI、Anthropic、OpenRouter 及本地 Ollama 的 token 开销，托盘常显当日花费；达到小时/日美元上限后自动阻断出站 API 请求，防止失控脚本烧钱。同时跟踪本地 Ollama 与 llama.cpp 的 tokens/sec 与 GPU 功耗。Windows 提供 MSI 安装包与 PowerShell 一行安装，任何 OpenAI 兼容工具通过设置 base URL 接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托盘实时显示当日 AI 花费
- 达到小时/日预算上限后自动阻断出站 API 请求
- 零代码代理方式接入，兼容 OpenAI 兼容工具
- 跟踪本地 Ollama/llama.cpp 的 tokens/sec 与 GPU 功耗

## 适用场景

- 运行自主编码 agent 时防止死循环烧光余额
- 设定小时/日预算上限控制 API 开销
- 监控本地模型运行的 token 速率与功耗

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: Autonomous coding agents can burn \$50 in 10 minutes if stuck in an infinite loop. **TokenPulse** acts as a local p
> L22: - 🛑 **Hard Budget Kill-Switch:** Automatically blocks outbound API requests once your hourly or daily dollar cap is
> L23: - 🔌 **Zero-Code Proxy:** Works with Cursor, Claude Code, Open Interpreter, LangChain, and custom scripts via `local

## 星数曲线

```mermaid
xychart-beta
    title "elsyegvirre/TokenPulse 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 136 --> 289
    line [148, 277, 277]
```

2026-12-30 148 → 2027-01-02 277（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `252c60714be4` · [字段定义](../../DATASET.md)*
