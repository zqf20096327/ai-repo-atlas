# Routstr/routstr-core

⭐ 86 · Python · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/Routstr/routstr-core) · [官网](http://docs.routstr.com/) · 组织维护

**面向 AI 推理节点的去中心化支付反向代理**

Routstr Core 是一个基于 FastAPI 的反向代理，部署在 OpenAI 兼容 API 前面，按请求计费：通过 Nostr 发布与发现节点，用 Cashu 实现比特币小额隐私支付。用户/开发者将 OpenAI 兼容 SDK 指向某个 Routstr 节点并以 Cashu token 付费；提供方可用 Docker compose 启动节点，节点启动即向 Nostr 发布自身，支持私有模式（仅回环、延后发布）、CLI token 管理与端口配置。提供 provider/client 文档与示例脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 前置的按请求计费反向代理
- Nostr 节点发现 + Cashu 比特币小额支付
- Docker compose 一键启动 provider 节点，支持 --private 私有模式
- CLI token 与 routstr CLI 管理节点

## 适用场景

- 将 OpenAI SDK 指向去中心化节点并按次付费调用模型
- 把自己的 OpenAI 兼容后端发布为可发现、可付费的 provider 节点
- 在不暴露身份/银行卡的情况下为 API 调用付费

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: This repo contains Routstr Core: a FastAPI-based reverse proxy that sits in front of OpenAI-compatible APIs and han
> L8: Routstr is a decentralized protocol for permissionless, private, and censorship-resistant AI inference. It combines 

## 星数曲线

```mermaid
xychart-beta
    title "Routstr/routstr-core 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-25", "2026-12-01"]
    y-axis "stars" 84 --> 87
    line [85, 86, 85, 86, 85, 86, 86]
```

2026-10-29 85 → 2026-12-01 86（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `c93a15778d3f` · [字段定义](../../DATASET.md)*
