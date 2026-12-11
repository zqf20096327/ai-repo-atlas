# kalenmike/clara

⭐ 4 · TypeScript · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/kalenmike/clara) · [官网](https://clara.kalenmichael.com) · 个人维护

**多编码 Agent 的工作区聚合：统一接入、远程访问与自托管**

Clara 是面向多 harness 编码 Agent 的模块化工作区：把 OpenCode、Claude Code、Pi 等代理接入同一 Spaces 与线程体系，支持本地、SSH 或 Docker 容器内运行代理，并通过端到端加密中继实现无公网 IP/端口转发的远程访问。默认自托管，hub 运行在用户自己的硬件上；提供 web、桌面、终端三种客户端及 SDK 与 headless 服务器。安装通过官方脚本完成，组件经签名清单校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenCode、Claude Code、Pi 共享同一 Spaces 与线程
- 端到端加密中继，无需公网 IP 或端口转发
- 默认自托管，代码与凭据留在本地硬件
- 提供 SDK 与 headless 服务器供自建客户端

## 适用场景

- 在手机/桌面/终端统一访问多个编码 Agent
- 远程操控家中或容器里运行的代理而不暴露端口
- 用 SDK 构建自己的 Agent 客户端界面

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15:  The modular workspace for multi-harness coding agents.
> L24: - **Every agent, one place.** OpenCode, Claude Code, and Pi share the same Spaces
> L32:  terminal app — or build exactly what you need on the SDK and headless server.

## 星数曲线

```mermaid
xychart-beta
    title "kalenmike/clara 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-11"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-07 4 → 2026-12-11 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7d00cd910379` · [字段定义](../../DATASET.md)*
