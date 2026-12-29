# irahardianto/pi-mcp-extension

⭐ 15 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/irahardianto/pi-mcp-extension) · [官网](https://pi.dev/packages/pi-mcp-extension) · 个人维护

**为 Pi 编码代理接入 MCP 服务器的客户端扩展**

Pi 编码代理的 MCP 客户端扩展，可替代其内置 builtin:mcp。支持 stdio、streamable-http 与旧版 sse 三种传输，提供 lazy/eager 生命周期、mcp_status/mcp_connect 等代理工具、/mcp 系列斜杠命令、OAuth 2.1（PKCE+DCR）认证、健康检查重连与脱敏诊断日志。配置文件支持 JSONC 注释，需 Node.js 22+ 与 Pi 编码代理，经 pi install 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 stdio、streamable-http 与旧版 sse 三种 MCP 传输
- OAuth 2.1 认证（PKCE + DCR）与按服务器隔离的令牌存储
- lazy/eager 生命周期与 mcp_status/mcp_connect 代理工具
- 脱敏调试日志与确定性工具排序

## 适用场景

- 让 Pi 编码代理连接远程 Streamable HTTP MCP 服务器
- 需要接入仅支持旧版 sse 传输的 MCP 服务器
- 为多个 MCP 服务器配置 OAuth 认证与按需启停

## 场景标签

 · 领域:AI 开发工具/MCP 客户端

## 证据(README 行号)

> L12: **Production-hardened Model Context Protocol (MCP) client extension for the Pi coding agent.** Connect Pi to `stdio
> L18: Pi 1.x ships a built-in MCP extension (`builtin:mcp`). `pi-mcp-extension` is a drop-in replacement focused on **rel

## 星数曲线

```mermaid
xychart-beta
    title "irahardianto/pi-mcp-extension 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-16", "2026-12-29"]
    y-axis "stars" 11 --> 16
    line [12, 14, 15, 15]
```

2026-11-30 12 → 2026-12-29 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `357f27b869b3` · [字段定义](../../DATASET.md)*
