# iq-stream/iq-stream

⭐ 7 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/iq-stream/iq-stream) · [官网](https://iq-stream.dev) · 个人维护

**后端 AI Agent 回答经 SSE 高速并发推送至浏览器**

用 Rust 编写的流式中继服务器：应用后端将 AI Agent 逐步生成的回答分块通过带签名的 token POST 发布到 IQ-Stream，所有订阅的浏览器经 Server-Sent Events 同步接收，断线重连后从上次位置继续，不丢失不重复。单二进制交付，默认内置 Redis、SQL 数据库与 Let's Encrypt 证书支持，可用 --no-default-features 裁剪；完全通过环境变量配置，支持 HTTPS/HTTP2、云负载均衡后置部署与纯 HTTP 内网发布端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 SSE 的发布/订阅流式推送，断线后从断点续传
- pub/sub 双 token 签名机制区分发布端与浏览器订阅端
- 内置 Let's Encrypt 自动签发与续期，支持 HTTP/2 与后量子密钥交换
- Rust 单二进制，可用 --no-default-features 裁剪依赖

## 适用场景

- 把 LLM Agent 的回答实时流式推送到网页前端
- 多浏览器同时跟随同一条 Agent 回答的直播场景
- 为自托管服务配置自动 HTTPS 证书与续期

## 场景标签

 · 领域:LLM 基础设施/流式传输

## 证据(README 行号)

> L3: IQ-Stream relays the output of an AI agent from your application backend to your users' browsers as it is generated.
> L5: This guide explains how to build the server, run it in each of its modes, connect your apps, and operate it. Client 

## 星数曲线

```mermaid
xychart-beta
    title "iq-stream/iq-stream 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-26"]
    y-axis "stars" 2 --> 8
    line [3, 5, 6, 7, 7]
```

2026-12-17 3 → 2026-12-26 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `65353bf365ac` · [字段定义](../../DATASET.md)*
