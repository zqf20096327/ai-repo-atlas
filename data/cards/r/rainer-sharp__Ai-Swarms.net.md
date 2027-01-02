# rainer-sharp/Ai-Swarms.net

⭐ 20 · Go · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/rainer-sharp/Ai-Swarms.net) · [官网](https://www.sestig.de/projekte.html) · 个人维护

**跨设备 P2P 组网本地 LLM，提供 OpenAI 兼容端点**

用 Go/libp2p 将多台机器上已有的模型服务器（Ollama、llama.cpp、vLLM、LM Studio）连接成 P2P 网络，节点可穿透 NAT 互发现；应用以单一 OpenAI 兼容端点（127.0.0.1:7711/v1）访问整个群集，支持按模式协作（专家模型、并行合成、跨家族草稿-审阅），响应标注各模型贡献。提供私有/群组/开放三种网络、按请求的可见性控制与节点资源上限。需已有 OpenAI 兼容推理服务器；协议版本 0.1，未通过安全审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容 API 端点，含工具调用，可接 Open WebUI/IDE/coding agents
- 节点经 P2P/DHT 互发现，支持 NAT/CGNAT 穿透，无中心服务器
- 草稿-审阅等协作模式，响应标注各模型贡献
- 按请求可见性控制与节点贡献者信用机制

## 适用场景

- 把家里和办公室的多台设备上的本地模型组成一个可用端点
- 小团队/社群在不依赖云服务商的情况下共享模型资源
- 为本地应用与 IDE 提供统一的多模型接入地址

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L22: **Local language models form a team – across computers, sites and people.** AI-Swarms.net connects the computers on
> L50: **An LLM swarm, not an agent swarm.** “AI swarm” usually means a framework in which one program steers several agen
> L56: - **One endpoint for all models:** OpenAI-compatible API at `http://127.0.0.1:7711/v1` for Open WebUI, IDEs and cod

## 星数曲线

```mermaid
xychart-beta
    title "rainer-sharp/Ai-Swarms.net 星数(近 8 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 21
    line [3, 11, 15, 16, 17, 19, 20, 20]
```

2026-12-20 3 → 2027-01-02 20（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ee0d25a7e7a4` · [字段定义](../../DATASET.md)*
