# VerdGard/InterGate

⭐ 13 · Python · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/VerdGard/InterGate) · 个人维护 · 中文 README

**在 Termux/Linux 上运行的多上游 AI API 中转网关**

基于 FastAPI 的自托管 API 中转网关：把多家 AI 服务商的上游 Key 收进一个网关，对外暴露 OpenAI 兼容接口（/v1/chat/completions、/v1/models、/v1/embeddings）。核心机制包括 6 种负载均衡策略、失败自动冷却与切换、IP/全局/Key 限流与自适应 TPM、响应缓存、多租户 Token 隔离、AES-256-GCM 密钥加密落盘，以及带 7 个页签的 Web 控制台。提供 Termux 与 Linux 的安装脚本及 Docker Compose 部署，Prometheus 指标可接 Grafana。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 OpenAI 兼容接口接入 openai/anthropic/google/azure 等多提供商，支持自定义 Base URL
- 6 种负载均衡（轮询/加权/优先级/最少连接/响应时间/智能评分）与失败自动切换
- 多租户 Token 体系：独立日额度、RPM、模型白名单与提供商限定
- 上游 Key 以 AES-256-GCM 加密存储，管理接口脱敏与网关 Key 鉴权

## 适用场景

- 在 Android 手机 Termux 上自建 API 中转，把多家服务商 Key 统一管理
- 给 ChatBox、NextChat、Open WebUI 等客户端共享一批高可用 Key
- 把网关共享给团队多人时按租户做额度与模型白名单隔离
- 通过 Prometheus/Grafana 监控各 Key 用量与缓存命中率

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: # InterGate · AI API 智能中转网关
> L8: 把手上的一堆 AI 服务商 API Key 收进一个网关:统一 OpenAI 兼容接口、多 Key 负载均衡、
> L219: |代理网关|`http://0.0.0.0:51234`|OpenAI 兼容 API(`/v1/chat/completions`、`/v1/models`、`/v1/embeddings` …)|

## 星数曲线

```mermaid
xychart-beta
    title "VerdGard/InterGate 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `2c6f10f9dde7` · [字段定义](../../DATASET.md)*
