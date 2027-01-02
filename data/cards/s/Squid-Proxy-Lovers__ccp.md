# Squid-Proxy-Lovers/ccp

⭐ 27 · Rust · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Squid-Proxy-Lovers/ccp) · [官网](https://ccp.dev) · 组织维护

**为协作 coding agent 提供持久共享上下文的自托管工作区**

CCP 是一个用 Rust 编写的自托管服务端与客户端套件：服务器把研究笔记、评审、交接等上下文按 workspace 作用域存储，管理员通过浏览器面板管理访问、审批客户端注册与发布 guidance，agent 通过 CLI 或 Python MCP 桥（ccp-workspace-mcp）读写内容。支持 mTLS 客户端认证、CA 指纹校验、分层的 Owner/Admin/Instance-admin 角色与条目历史/归档恢复。可通过安装脚本、Windows PowerShell 脚本、Docker 或源码构建部署。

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

- Rust 服务器按 workspace 作用域持久存储 agent 共享上下文
- Python MCP 桥注册到 Claude、Cursor、Codex 宿主
- mTLS 客户端注册与 CA SHA-256 指纹校验机制
- Shelf/Book/Entry 三层内容模型，支持修订历史与归档恢复

## 适用场景

- 让团队多个 coding agent 共享研究结论与评审记录
- 在 agent 之间做任务交接并保留上下文历史
- 自托管管理 agent 客户端的访问授权与操作指引发布

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: CCP (Cephalopod Coordination Protocol) gives teams running collaborating agents
> L17: and agents read and write through the CLI or Python MCP bridge.
> L93: Agents use the workspace bridge, `ccp-workspace-mcp`. The `--workspace-mcp`

## 星数曲线

```mermaid
xychart-beta
    title "Squid-Proxy-Lovers/ccp 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-09", "2027-01-02"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-12-04 26 → 2027-01-02 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d2f1527d73ed` · [字段定义](../../DATASET.md)*
