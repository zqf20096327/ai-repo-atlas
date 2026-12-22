# Squid-Proxy-Lovers/ccp

⭐ 27 · Rust · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Squid-Proxy-Lovers/ccp) · [官网](https://spl.team/ccp) · 组织维护

**为协作 agent 提供持久共享上下文的客户端-服务器协议**

CCP 是一个基于 Rust 的客户端-服务器协议，为运行协作 agent 的团队提供持久共享上下文，用于研究、评审与任务交接。Rust 服务器将上下文存储在按作用域划分的 workspace 中；管理员通过浏览器面板管理访问；agent 经 CLI 或 Python MCP 桥接读写内容。安全机制包括 mTLS 客户端认证、注册链接中的 CA pin 校验、一次性 owner/instance admin 密钥。采用 AGPL-3.0-or-later 许可，由团队维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 服务器按 workspace 作用域存储共享上下文，支持条目修订与历史、归档恢复
- CLI 注册流程校验 CA pin、服务器名与实例身份后发送密钥，密钥不进入 shell 历史
- Python MCP 桥接可注册到 Claude、Cursor、Codex 等 host
- 管理员经浏览器面板管理客户端准入、权限授予与全局 guidance

## 适用场景

- 多个协作 agent 之间交接研究材料与评审记录
- 团队通过 workspace 控制各 agent 客户端的读写权限
- 为接入 MCP 的 agent host 提供持久共享知识存储

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: CCP (Cephalopod Coordination Protocol) gives teams running collaborating agents
> L15: persistent, shared context for research, reviews and handoffs. A Rust server
> L17: and agents read and write through the CLI or Python MCP bridge.

## 星数曲线

```mermaid
xychart-beta
    title "Squid-Proxy-Lovers/ccp 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-09", "2026-12-22"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-23 25 → 2026-12-22 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `373ea3dc8301` · [字段定义](../../DATASET.md)*
