# gebruder/wirken

⭐ 227 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/gebruder/wirken) · [官网](https://wirken.ai) · 组织维护

**企业级自主代理网关：隔离通道、凭证保险库与审计日志**

位于团队消息渠道与 AI 代理之间的网关，单二进制（Rust 静态编译）分发。消息进入渠道后唤醒代理，代理的文件读取、API 与工具调用先经网关控制：三层权限模型、代理不可信假设、凭证存于加密保险库不暴露给模型、shell 命令默认在无网络的一次性容器中执行、每次工具调用写入哈希链审计日志。支持代理模式为外部代理与 MCP 客户端提供同等记录与拦截。模型连接提供商无关，按代理配置预算上限。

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

## 能力要点

- 哈希链审计日志，支持链头签名与离机密钥校验
- 凭证保险库：令牌与密钥在边缘注入，代理与 LLM 不可见
- shell 命令默认在无网络的一次性容器沙箱运行
- 代理模式让外部代理与 MCP 客户端过同一控制门

## 适用场景

- 安全团队对代理行为做权限管控与审计
- 通过 Telegram/Discord/Slack 等渠道接入代理
- 为外部编码代理提供凭证托管与调用记录

## 场景标签

`网络安全` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Wirken is the enterprise gateway for autonomous agents: the switchboard
> L14: points its model base URL and its MCP client at Wirken and holds a Wirken
> L60:  proxy mode another agent's model calls go through Wirken

## 星数曲线

```mermaid
xychart-beta
    title "gebruder/wirken 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 220 --> 228
    line [221, 222, 223, 222, 223, 224, 225, 226, 227, 227]
```

2026-11-27 221 → 2026-12-26 227（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f4518ba7d678` · [字段定义](../../DATASET.md)*
