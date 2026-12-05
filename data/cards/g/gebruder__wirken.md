# gebruder/wirken

⭐ 223 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/gebruder/wirken) · [官网](https://wirken.ai) · 个人维护

**面向企业的自主代理网关：身份、隔离、凭据保管与审计**

Wirken 是部署在团队消息渠道与 AI 代理之间的企业级网关，以单个静态 Rust 二进制分发。核心机制包括：凭据存于加密 vault、不向模型与代理暴露；每次工具调用写入哈希链审计日志并带签名链头；三级权限模型与逐代理预算上限；shell 命令默认在无网络的临时容器中执行；另以代理模式为不自带的编码代理或脚本提供模型调用记录与工具调用管控。运行前提是 Linux/macOS/Windows 与至少一个模型端点，Docker 用于默认沙箱。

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

- 加密 vault 托管凭据，代理与 LLM 不可见
- 哈希链审计日志，支持离机密钥校验（audit verify --anchor）
- 三级权限模型 + 无网络容器沙箱 + 代理逐次审批
- 代理模式为外部 MCP 客户端/编码代理提供同样的记录与门控

## 适用场景

- 让团队成员通过 Slack/Teams/Telegram 等渠道调用代理，同时满足安全审计要求
- 为不信任的编码代理或脚本收口模型调用与工具调用
- 在内网或气隙主机上运行受控代理
- 开展权限策略编写与红队演练（附 workshop 与 demo 脚本）

## 场景标签

`网络安全` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Wirken is the enterprise gateway for autonomous agents: the switchboard
> L13: It also stands in front of agents it does not run. A coding agent or a script
> L34: A message comes in on a channel, Wirken wakes an agent to handle it, and every

## 星数曲线

```mermaid
xychart-beta
    title "gebruder/wirken 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-12-04", "2026-12-05"]
    y-axis "stars" 189 --> 226
    line [193, 192, 196, 211, 212, 213, 214, 215, 217, 218, 219, 220, 221, 222, 223]
```

2026-11-02 193 → 2026-12-05 223（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `fd0fb3b552e2` · [字段定义](../../DATASET.md)*
