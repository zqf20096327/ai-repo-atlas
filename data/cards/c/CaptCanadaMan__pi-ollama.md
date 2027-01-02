# CaptCanadaMan/pi-ollama

⭐ 15 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/CaptCanadaMan/pi-ollama) · 个人维护

**为 pi 编码代理提供 Ollama 本地模型的一等接入扩展**

以 pi 扩展形式运行的 Ollama 原生 provider：直连 Ollama /api/chat，处理流式输出、工具调用、num_ctx 上下文管理与溢出报告、模型级 thinking 控制、模型预加载与驻留策略，以及 tokens/秒遥测。面向在自己硬件上通过 pi 编码代理运行本地/自托管模型的用户，无需修改 pi 核心。依赖 pi、Ollama 0.12.5+（溢出检测）与 Node.js 22.19+；不负责下载模型或配置 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 安装:github 包 `release-assets` 月下载无数据

## 能力要点

- 直连 Ollama 原生 /api/chat，支持流式与工具调用
- 每请求显式 num_ctx，0.12.5+ 可检测上下文溢出而非静默丢弃
- 模型感知 thinking 控制与后台 warm-up 预加载
-  tokens/秒遥测与命名服务器、bearer-token 自托管配置

## 适用场景

- 让 pi 编码代理通过本地 Ollama 模型运行工具调用任务
- 在自托管 Ollama 服务器上管理多模型与上下文长度
- 排查本地编码代理的流式失败与上下文溢出问题

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: pi-ollama is a native Ollama provider for pi. It connects directly to Ollama's `/api/chat` API and handles the thing
> L9: It runs as a pi extension. No pi core changes, hosted account, or separate service are required. Use Ollama on the s

## 星数曲线

```mermaid
xychart-beta
    title "CaptCanadaMan/pi-ollama 星数(近 3 点)"
    x-axis ["2026-12-03", "2027-01-01", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bffab9de6503` · [字段定义](../../DATASET.md)*
