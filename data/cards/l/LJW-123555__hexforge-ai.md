# LJW-123555/hexforge-ai

⭐ 3 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/LJW-123555/hexforge-ai) · 个人维护 · 中文 README

**把 AI Agent 接入安全工具链的 MCP 工作台**

以 MCP 服务器与客户端形式封装安全测试工具链：150 个 MCP 工具、156 条 Flask HTTP 路由，覆盖侦察、Web 安全、网络、云、取证、密码与逆向分析；每个工具包装外部二进制（nmap、nuclei、ffuf 等）并通过 HTTP 转发执行。支持 stdio/SSE/streamable-http 三种 MCP 传输，可配置到 Claude Desktop/Cursor 等 MCP 客户端；提供逐工具/逐路由源码提取与可检索目录。实际检测依赖目标环境中安装的外部工具，安装脚本随仓库提供。面向把 AI Agent 接上真实安全工具链的工程师与授权测试团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 150 个 MCP 工具 + 156 条 HTTP 路由，覆盖侦察/Web/网络/云/取证
- MCP 支持 stdio、SSE、streamable-http，可配置到 Claude Desktop/Cursor/Cline/Trae
- 124 个外部工具命令的依赖安装脚本（Windows/WSL/Kali）
- 307 份逐工具/逐路由源码文件与 catalog.json 可检索目录

## 适用场景

- 让 AI Agent 通过 MCP 调用真实安全测试工具链
- 把安全工具服务端部署到 WSL/Docker/Kali 供远程 MCP 客户端连接
- 学习 MCP 协议与安全自动化集成的开发者参考

## 场景标签

`网络安全` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: **把 AI Agent 变成可执行的安全测试工作台：150 个 MCP 工具 + 156 条 HTTP API 路由，一键部署到 WSL / Docker / Kali。**
> L21: - **部署方式**：本地、WSL、Docker、Kali 虚拟机或远程 SSH；MCP 支持 stdio、SSE、streamable-http
> L59: 作为 MCP server 配置到 Claude Desktop / Cursor / Cline / Trae 等：

## 星数曲线

```mermaid
xychart-beta
    title "LJW-123555/hexforge-ai 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9b933d6e5656` · [字段定义](../../DATASET.md)*
