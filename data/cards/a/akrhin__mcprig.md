# akrhin/mcprig

⭐ 7 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/akrhin/mcprig) · [官网](https://akrhin.github.io/mcprig/) · 个人维护

**自托管 MCP 网关：单 Go 二进制把多 MCP 服务器收敛为十个元工具**

以单个静态 Go 二进制运行的 MCP 网关，将多个 MCP 服务器挂在同一 MCP 端点后，把各服务器的工具目录折叠为十个元工具，按命名集合分组、每集合独立进程/端口/密钥，并提供 Web 面板管理注册表、密钥与实时调用尾流。stdio 服务器可用 bubblewrap 沙箱隔离，远程服务器支持 OAuth；面向自托管多个 MCP 服务器的用户，缓解客户端上下文被大量工具列表占用的问题。当前为 Pre-1.0、单人维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 十个元工具替代完整工具目录，削减客户端上下文占用
- Web 面板管理注册表、密钥、集合与实时调用尾流
- stdio 服务器 bubblewrap 沙箱（只读根、无网络、prlimit）
- 单个静态二进制，无运行时依赖

## 适用场景

- 自托管大量 MCP 服务器时压缩客户端上下文
- 为不同 agent 集合分发独立端点与密钥
- 在沙箱中隔离运行不受信任的 stdio MCP 服务器

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: One static Go binary that serves many MCP servers through a single MCP endpoint, with a web panel.
> L10: context before it asks anything. mcprig puts them behind ten meta-tools, groups
> L17: - Ten meta-tools instead of a whole tool catalogue

## 星数曲线

```mermaid
xychart-beta
    title "akrhin/mcprig 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-20", "2026-12-22"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-04 6 → 2026-12-22 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `a85ce058eb88` · [字段定义](../../DATASET.md)*
