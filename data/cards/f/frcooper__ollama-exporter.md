# frcooper/ollama-exporter

⭐ 50 · Python · Unlicense · 推送 2026-12-02 · [GitHub](https://github.com/frcooper/ollama-exporter) · 个人维护

**为 Ollama 提供指标采集与 HTTP 代理的 Prometheus 导出器**

位于应用与 Ollama 之间的代理层：转发所有 Ollama API 端点（含 OpenAI 兼容 /v1 接口）并采集请求计数、响应耗时、模型加载时间、token 用量与生成速率等指标，经 /metrics 供 Prometheus 抓取；附带取消已断开请求与推理总时限控制机制。可用 Python（3.11+）本地运行、Docker 构建运行或 WSL 容器（wslc）运行，项目自带两份 Grafana 仪表盘 JSON；不发布容器镜像，需本地构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 透明流式代理覆盖全部 Ollama API 端点，含 OpenAI 兼容 /v1/*
- 采集请求计数、响应/加载/评估时长、token 用量与生成速率共 9 类指标
- 客户端断开时取消上游生成，并为推理请求设置总时限
- 附带两份 Grafana 仪表盘 JSON 可直接导入

## 适用场景

- 用 Prometheus 监控本地 Ollama 实例的推理负载与 token 消耗
- 在不改动应用代码的情况下为 Ollama 流量加一层可观测性代理
- 在 Grafana 仪表盘中查看按模型统计的请求量与生成速率

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A Prometheus exporter and HTTP proxy for Ollama. Point applications at the
> L9: Prometheus  -> Exporter :8000/metrics
> L22: - **Transparent streaming proxy** for every Ollama API endpoint, including the

## 星数曲线

```mermaid
xychart-beta
    title "frcooper/ollama-exporter 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-06"]
    y-axis "stars" 47 --> 51
    line [48, 49, 48, 49, 50, 50]
```

2026-11-01 48 → 2026-12-06 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `38c089b4ab7f` · [字段定义](../../DATASET.md)*
