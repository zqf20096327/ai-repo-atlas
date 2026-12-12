# srevinsaju/simkl-mcp

⭐ 10 · Rust · MIT · 推送 2026-11-28 · [GitHub](https://github.com/srevinsaju/simkl-mcp) · [官网](https://mcp.simkl.srev.in) · 个人维护

**给 Claude 等客户端接入 Simkl 追剧数据的 MCP 服务器**

为 Simkl（影视/动漫追踪服务）提供的 MCP 服务器：暴露 search、get_library、up_next、calendar、rate、mark_watched 等读写工具，使 Claude 及其他支持远程 MCP+OAuth 的客户端能查询与更新观看记录。支持 MCP Apps 时列表渲染为海报卡片。提供托管端点与自托管：单一 Rust 二进制，内含 OAuth 2.1 授权服务器与 SQLite 存储，可用 Dockerfile 或 cargo 构建部署；旧版 TypeScript 服务器在切换完成前仍可从本仓库部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个读工具与 5 个写工具覆盖 Simkl 的查询、状态、观看与评分操作
- 支持动态客户端注册，兼容任何支持远程服务器 OAuth 的 MCP 客户端
- MCP Apps 宿主中渲染海报网格与详情卡片，其他客户端回退为文本
- 自托管为单一 Rust 二进制：MCP 端点 + OAuth 2.1 服务器 + SQLite

## 适用场景

- 在 Claude 里询问最近看完的剧集并获得海报网格卡片
- 通过对话把标题移入观看列表、标记看过的集数、打分
- 自托管一个连接自己 Simkl 账号的私有 MCP 服务器

## 场景标签

 · 领域:AI 应用工具/MCP 基础设施

## 证据(README 行号)

> L5: An MCP server for Simkl: ask Claude what you've watched, what to watch next and what's airing, and have it update yo
> L23: Any MCP client that supports remote servers with OAuth works the same way: the server supports Dynamic Client Regis
> L59: The server is one Rust binary: the MCP endpoint at `/mcp`, an OAuth 2.1 authorization server in front of Simkl's AU

## 星数曲线

```mermaid
xychart-beta
    title "srevinsaju/simkl-mcp 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-04 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1f301cf13d84` · [字段定义](../../DATASET.md)*
