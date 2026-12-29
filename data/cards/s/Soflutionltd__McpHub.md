# Soflutionltd/McpHub

⭐ 14 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Soflutionltd/McpHub) · [官网](https://soflutionltd.github.io/McpHub/) · 组织维护

**本地 MCP 网关：为多个 AI 应用统一接入并管理 MCP 服务器**

用 Rust 编写的本地 MCP 网关，把多个 MCP 服务器集中启动一次，供 Claude Code、Cursor、Claude Desktop、VS Code、Windsurf 等客户端共用；客户端通过 7 个原生工具搜索目录并调用工具，仅返回所需结果以减少上下文占用。机制包括 macOS Keychain 存密钥、沙箱运行服务器、工具变更隔离、审计日志、基于 MCP Registry 的 Library 安装与信任分策略、签名自更新。Windows 无沙箱；内置连接器不受其影响。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多个编辑器共享一份 MCP 服务器进程，密钥存入 macOS Keychain
- macOS 沙箱隔离服务器进程，工具变更被隔离待批准，记录审计日志
- 从官方 MCP Registry 的 Library 安装服务器，含信任分阈值与代理安装限制
- minisign 签名的自更新机制，支持灰度发布与失败回滚

## 适用场景

- 在多个 AI 客户端中共用同一组 MCP 服务器
- 把编辑器配置中的明文密钥迁移到系统钥匙串
- 审计并控制 agent 对 MCP 工具的调用与安装

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: McpHub. More tools. Fewer tokens. One local MCP gateway for all your AI apps.
> L3:  Connect your MCP servers once. Use them across Claude Code, Cursor, Claude Desktop, VS Code and Windsurf.
> L51: - **Yes, if you use several MCP servers**, or the same ones in more than one app (Claude Code and Cursor, say): Mcp

## 星数曲线

```mermaid
xychart-beta
    title "Soflutionltd/McpHub 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-29"]
    y-axis "stars" 9 --> 15
    line [10, 12, 13, 14, 14]
```

2026-11-30 10 → 2026-12-29 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `040a0d74616e` · [字段定义](../../DATASET.md)*
