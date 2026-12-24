# LogneBudo/llmxray

⭐ 30 · Vue · Apache-2.0 · 推送 2026-11-04 · [GitHub](https://github.com/LogneBudo/llmxray) · [官网](https://lognebudo.github.io/llmxray/) · 个人维护

**本地 LLM 观测代理：透视 Ollama 每次调用的缓存与耗时**

以代理形式运行在 Ollama 前面，监听 11435 端口并原样转发请求，同时记录每次调用的 token 数、缓存命中、prefill/生成速度、工具调用与守护进程裁剪行为。提供 Live、Prompt X-ray、Runs 瀑布图、Shared box、GPU 显存地图、Tool calls 评测、Cache Lab 与协议对比页面；另附 7 个只读 MCP 工具供 agent 自诊断，可导出 OpenTelemetry trace 到 Jaeger/Phoenix/Langfuse/Grafana。数据仅存本地 30 天。需已运行的 Ollama 与至少一个已拉取模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11435 端口透明代理，行为与 Ollama 一致并转发全部请求
- Prompt X-ray 按比例可视化缓存命中、重读与被裁剪部分
- 7 个只读 MCP 工具，agent 可自查调用质量与缓存问题
- OpenTelemetry 导出至 Jaeger/Phoenix/Langfuse/Grafana

## 适用场景

- 排查本地 agent 每轮调用为何丢失 prompt 缓存
- 对比多个客户端工具对同一 Ollama 的影响
- 评估显存能否再装一个模型
- 测量系统提示词调整对 prefill 速度的收益

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L22:  what was cached, what was read again, what the daemon silently cut, which tool evicted which model. No cloud. No A
> L63: Now point your tools at **http://localhost:11435** instead of Ollama's 11434: VS Code Copilot, Open WebUI, Continue
> L151: 1. Send your Ollama calls to port **11435** instead of 11434. It behaves exactly like Ollama and forwards everythi

## 星数曲线

```mermaid
xychart-beta
    title "LogneBudo/llmxray 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-24"]
    y-axis "stars" 28 --> 31
    line [29, 30, 29, 30, 30]
```

2026-11-25 29 → 2026-12-24 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5c659265541e` · [字段定义](../../DATASET.md)*
