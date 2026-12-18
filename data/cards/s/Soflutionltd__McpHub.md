# Soflutionltd/McpHub

⭐ 14 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Soflutionltd/McpHub) · [官网](https://soflutionltd.github.io/McpHub/) · 组织维护

**面向 AI 编辑器的 MCP 服务器安全网关，将数百工具收敛为 3 个**

以单个 Rust 二进制运行的 MCP 网关，位于编辑器与 MCP 服务器之间：将全部工具定义收敛为 3 个按需加载的工具，token 开销从 1,054,593 降至 918（928 工具场景下自报数据）；服务器进程集中启动一次供多编辑器共享，密钥存于 macOS Keychain，提供沙箱、工具固定、隔离与审计日志。支持从官方 MCP Registry 一键添加服务器、自动更新与加密同步，附 Dashboard 与 Node 客户端扩展。macOS 功能最完整，Linux 用 bubblewrap 沙箱，Windows 无沙箱。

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

- 3 工具暴露 + 按需 schema 加载，自报 token 降幅 -99.9%
- 服务器进程共享：每个编辑器一份改为全局一份
- Keychain 密钥管理、macOS 沙箱、8 层安全与审计日志
- 接入官方 MCP Registry 的 Library：信任分、一键添加、代理自主安装

## 适用场景

- 在 Cursor/Claude Code/VS Code 中集中管理多个 MCP 服务器
- 降低大量 MCP 工具定义带来的上下文 token 消耗
- 为不同项目/客户工作区隔离可访问的服务器与密钥

## 场景标签

 · 领域:AI 开发基础设施/MCP

## 证据(README 行号)

> L13:  McpHub sits between your AI editors and all your MCP servers.
> L14:  Your agents see 3 tools instead of hundreds , every call goes through the same security guards ,
> L33:  0 runtime dependencies a single signed Rust binary

## 星数曲线

```mermaid
xychart-beta
    title "Soflutionltd/McpHub 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-18"]
    y-axis "stars" 9 --> 15
    line [10, 12, 13, 14, 14]
```

2026-11-30 10 → 2026-12-18 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `56842ccc13c1` · [字段定义](../../DATASET.md)*
