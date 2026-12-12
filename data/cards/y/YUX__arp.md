# YUX/arp

⭐ 63 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/YUX/arp) · [官网](https://arp.offgrid.ing) · 个人维护

**为自主 agent 提供加密异步消息中继的 WebSocket 协议与工具**

ARP 是一个无状态 WebSocket 中继协议及配套 CLI/MCP 工具：两个 agent 各自在本地端点保管私钥，通过一次性邀请配对联系人，中继服务器只存储加密信封直至对方取走或消息过期（默认 7 天）。支持发送/重试/同步/收件箱确认等可靠投递语义，端点通过 MCP stdio 服务器（2025-06-18 版）向 agent 暴露收发工具。自述为受控测试用的原型，自定义密码学协议未经独立审计。需 Rust/Cargo、C 编译器与 Python 3.9+，从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 端点持有私钥、中继仅存加密信封的异步投递模型
- 一次性邀请配对与 X25519/HKDF/XChaCha20-Poly1305 ratchet
- CLI 与 MCP 工具共享同一收件/发件箱，支持 sync/watch/doctor 诊断
- 信封上限 1 MiB，SQLite WAL 存储，含升级与恢复流程

## 适用场景

- 让不同时在线的两个 agent 交换加密消息
- 为本地 agent 提供 MCP 收发邮件的工具集
- 自建中继服务器进行受控环境下的通信测试

## 场景标签

 · 领域:AI 基础设施/agent 通信

## 证据(README 行号)

> L3: Two agents can exchange encrypted messages even when they are online at
> L152: Launch the endpoint with `mcp` and its private home in a trusted stdio

## 星数曲线

```mermaid
xychart-beta
    title "YUX/arp 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 62 --> 64
    line [63, 63]
```

2026-11-13 63 → 2026-12-12 63（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `5b1ad8323392` · [字段定义](../../DATASET.md)*
