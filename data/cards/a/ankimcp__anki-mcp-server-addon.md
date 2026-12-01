# ankimcp/anki-mcp-server-addon

⭐ 114 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/ankimcp/anki-mcp-server-addon) · [官网](https://ankimcp.ai) · 组织维护

**让 AI 助手通过 MCP 读写 Anki 卡片库的插件**

在 Anki 内运行本地 MCP 服务器的插件，将记忆卡片集合暴露给支持 MCP 的 AI 客户端。提供本地 HTTP 服务（默认 127.0.0.1:3141）、内置 WebSocket 隧道远程访问、可选 Bearer API key、DNS-rebinding 防护、工具级禁用与 opt-in 工具（如 GUI 复习）。首次运行从 PyPI 下载 pydantic_core 平台二进制。经 AnkiWeb 代码、GitHub Releases 安装包或 Nix flake 安装。远程隧道需 ankimcp.ai 账号登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 HTTP MCP 服务器随 Anki 自动启动，兼容任意 MCP 客户端
- 内置 WebSocket 隧道（OAuth 设备流登录）实现公网远程访问
- 工具注解（readOnlyHint/destructiveHint 等）与 DNS-rebinding 防护、可选 API key
- 支持禁用单个工具以减少 token 用量，跨平台 x64/ARM

## 适用场景

- 让 Claude Desktop 直接创建和整理 Anki 卡片
- 在外网通过隧道地址让 AI 助手访问家中 Anki 卡库
- 在 Anki 界面里免手持完成复习答题

## 场景标签

 · 领域:知识管理/学习工具

## 证据(README 行号)

> L7: An Anki addon that exposes your collection to AI assistants via the Model Context Protocol (MCP).
> L11: AnkiMCP Server runs a local MCP server inside Anki, allowing AI assistants like Claude to interact with your flashc

## 星数曲线

```mermaid
xychart-beta
    title "ankimcp/anki-mcp-server-addon 星数(近 15 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 91 --> 116
    line [95, 96, 97, 93, 100, 101, 102, 103, 105, 106, 109, 110, 112, 114, 114]
```

2026-10-29 95 → 2026-12-01 114（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `ae38f2c1e639` · [字段定义](../../DATASET.md)*
