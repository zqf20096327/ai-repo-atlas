# dinglebear-ai/unraid

⭐ 163 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/dinglebear-ai/unraid) · 个人维护

**通过 MCP 工具查询、监控和管理 Unraid 服务器的双语言实现**

一个 monorepo，包含两个面向 Unraid GraphQL API 的 MCP server（Python 版 unraid-mcp 与 Rust 版 runraid）及三个 Unraid OS 插件。工具覆盖系统信息、Docker、VM、阵列/校验、通知、插件、rclone 与实时遥测。面向通过 Claude Code / Codex 等 agent 管理自托管 Unraid 服务器的用户；Python 版经 PyPI 分发，Rust 版为单一静态二进制，另提供插件 `.plg` 安装方式。Rust server 非只读，含查询与变更操作，按 `unraid:read` / `unraid:admin` scope 鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python 与 Rust 两个 MCP server，连接 Unraid GraphQL API
- 工具覆盖 Docker、VM、阵列/校验、通知、插件、rclone 与实时遥测
- 提供 Claude Code / Codex 插件市场一键安装清单
- Rust server 支持 bearer/OAuth 鉴权与 scope 级读写控制

## 适用场景

- 在 Claude Code 里查询 Unraid 阵列与 Docker 状态
- 通过 agent 执行 VM/Docker 生命周期与阵列启停等管理操作
- 在 Unraid 主机上以 OS 插件形式内置 MCP server

## 场景标签

 · 领域:自托管基础设施管理

## 证据(README 行号)

> L5: A monorepo of Unraid tooling: two MCP servers (Python and Rust) and three Unraid
> L18: |`unraid-py/`|**unraid-mcp** — Python MCP server (GraphQL), the flagship. Published to PyPI as `unraid-mcp`.|Python
> L23: |`agents/unraid-py/`|Claude Code / Codex plugin (`name: unraid-mcp`) for the Python server.|—|—|

## 星数曲线

```mermaid
xychart-beta
    title "dinglebear-ai/unraid 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 156 --> 163
    line [157, 158, 159, 158, 159, 161, 162, 162]
```

2026-12-04 157 → 2027-01-02 162（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b6c59e1bf6a3` · [字段定义](../../DATASET.md)*
