# gebruder/wirken

⭐ 227 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/gebruder/wirken) · [官网](https://wirken.ai) · 组织维护

**面向企业安全团队的自主 agent 网关：隔离、审计与凭证管控**

Wirken 定位为自主 agent 的企业网关，介于团队消息渠道与为其工作的 AI agent 之间。核心机制包括：加密凭证金库（令牌与密钥不经手模型与 agent）、哈希链防篡改审计日志并按发送者归因、三层权限模型、默认无网络容器沙箱执行 shell 命令、按 agent 的预算上限，以及代理模式让外部编码 agent 的模型调用与 MCP 工具调用经过同一道闸门。以单个静态 Rust 二进制分发，MIT 许可，支持各渠道独立进程隔离。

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

- 凭证存于加密金库，agent 与 LLM 均不可见
- 哈希链防篡改审计日志，每次工具调用先记录归因再执行
- 三层权限模型与无网络容器沙箱（默认）
- 代理模式：外部 agent 的模型调用与 MCP 工具调用经同一闸门

## 适用场景

- 为接入消息渠道的 AI agent 提供统一安全管控与审计
- 安全团队对 agent 行为做防篡改追溯与归因
- 让外部编码 agent 通过代理模式持有 Wirken 令牌而非平台密钥

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Wirken is the enterprise gateway for autonomous agents: the switchboard
> L12: points its model base URL and its MCP client at Wirken and holds a Wirken
> L30: ## How it works

## 星数曲线

```mermaid
xychart-beta
    title "gebruder/wirken 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-25", "2026-12-29"]
    y-axis "stars" 220 --> 228
    line [221, 222, 223, 222, 223, 224, 225, 226, 227, 227]
```

2026-11-30 221 → 2026-12-29 227（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `090095df7e8c` · [字段定义](../../DATASET.md)*
