# gebruder/wirken

⭐ 222 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/gebruder/wirken) · [官网](https://wirken.ai) · 组织维护

**为自主 agent 提供身份隔离、凭据保管与审计的企业网关**

位于团队消息渠道与 AI agent 之间的网关：接入 Telegram/Discord/Slack/Teams/Matrix 等渠道，为每个渠道隔离运行 agent，对文件读取、API 调用与工具执行逐项管控。凭据保存在加密 vault 中不暴露给模型；每次工具调用写入哈希链审计日志并附签名链头；shell 命令默认在无网络的临时容器中运行；提供三级权限模型与按 agent 的调用预算。还以代理模式为外部 agent 记录模型调用并管控 MCP 工具调用。以单个静态 Rust 二进制分发，MIT 许可。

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

- 凭据存于加密 vault，agent 与 LLM 不可见
- 哈希链审计日志，支持离机密钥校验（wirken audit verify）
- shell 默认在无网络临时容器中执行，出口可按允许清单管控
- 代理模式为外部客户端记录模型调用并网关化 MCP 工具调用

## 适用场景

- 安全团队为接入聊天渠道的 agent 建立最小权限与审批流
- 对 agent 的每次工具调用留存可验证的审计记录
- 让外部编码 agent 经代理使用托管凭据并记录全部调用

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: Wirken is the enterprise gateway for autonomous agents: the switchboard
> L34: A message comes in on a channel, Wirken wakes an agent to handle it, and every

## 星数曲线

```mermaid
xychart-beta
    title "gebruder/wirken 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 189 --> 226
    line [192, 196, 211, 212, 213, 214, 215, 217, 218, 219, 220, 221, 222, 223, 222, 222]
```

2026-11-07 192 → 2026-12-07 222（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ab9f91300b85` · [字段定义](../../DATASET.md)*
