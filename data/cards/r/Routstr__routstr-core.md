# Routstr/routstr-core

⭐ 87 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Routstr/routstr-core) · [官网](http://docs.routstr.com/) · 组织维护

**面向开发者/提供者的去中心化 AI 推理计费反向代理**

Routstr Core 是基于 FastAPI 的反向代理，部署在 OpenAI 兼容 API 前端，按请求处理计费：通过 Nostr 进行节点发现，通过 Cashu token 实现比特币微支付。用户/开发者将 OpenAI 兼容 SDK 指向 Routstr 节点即可付费调用；提供者可用 Docker 组合或 Python 脚本启动节点并发布到 Nostr。节点默认仅绑定 127.0.0.1，依赖外部反向代理与 HTTPS 公网地址，也支持 --private 私有模式延迟发布，并提供 CLI token 管理节点。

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

- 在 OpenAI 兼容 API 前提供按请求计费的反向代理
- Nostr 发现 + Cashu 私密比特币微支付的组合协议
- x-cashu 头携带 Cashu token 的付费调用方式
- Docker 部署节点并自动发布到 Nostr，含 CLI token 管理

## 适用场景

- 用自己的 OpenAI SDK 指向 Routstr 节点按次付费调用模型
- 作为 API 提供者部署节点并进入去中心化目录
- 在无需托管账号的情况下以 Cashu token 付费访问推理服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Routstr is a decentralized protocol for permissionless, private, and censorship-resistant AI inference. It combines 
> L10: This repo contains Routstr Core: a FastAPI-based reverse proxy that sits in front of OpenAI-compatible APIs and han
> L21: If you are a user/developer, you just point an OpenAI-compatible SDK at a Routstr node and pay with a Cashu token.

## 星数曲线

```mermaid
xychart-beta
    title "Routstr/routstr-core 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 85 --> 88
    line [86, 87, 87]
```

2026-11-27 86 → 2026-12-26 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a91282c6383e` · [字段定义](../../DATASET.md)*
