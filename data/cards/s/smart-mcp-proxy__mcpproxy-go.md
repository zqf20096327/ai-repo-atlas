# smart-mcp-proxy/mcpproxy-go

⭐ 479 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/smart-mcp-proxy/mcpproxy-go) · [官网](https://mcpproxy.app) · 组织维护

**给 AI Agent 提供 MCP 服务器统一安全接入的本地代理网关**

用 Go 编写的单二进制 MCP 代理：将数百个上游 MCP 服务器聚合为一个 HTTP 端点，供 Cursor、VS Code、Claude Desktop 等 AI 客户端接入。核心机制包括：新服务器隔离审查（quarantine）后才向 agent 开放工具、BM25 按需检索工具以减少上下文占用、按 read/write/destructive 意图校验调用、本地 Activity Log 审计与敏感数据检测。提供 macOS/Windows/Linux 安装包与内嵌 Web UI，macOS 另有菜单栏应用。README 明确其 token 节省仅在工具数超过盈亏平衡点后出现。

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

- 新服务器隔离审查机制：工具须经人工批准才暴露给 agent
- BM25 工具检索按需返回 schema，减少上下文占用
- 按 read/write/destructive 意图校验工具调用，全调用记入本地审计日志
- 可插拔安全扫描器（Snyk/Semgrep/Trivy 等），结果归一化为 SARIF

## 适用场景

- 让 Cursor 等 AI 客户端安全接入大量 MCP 服务器
- 自动执行（cron/CI）前预检所需工具是否就绪
- 审计 agent 实际调用了哪些工具及返回内容

## 场景标签

 · 领域:AI 基础设施/MCP 网关

## 证据(README 行号)

> L2:  MCPProxy — Supercharge AI Agents, Safely · One safe endpoint in front of every MCP server
> L29: - **Scale beyond API limits** – Federate hundreds of MCP servers while bypassing Cursor's 40-tool limit and OpenAI'

## 星数曲线

```mermaid
xychart-beta
    title "smart-mcp-proxy/mcpproxy-go 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 437 --> 482
    line [440, 441, 442, 443, 444, 445, 447, 448, 451, 453, 456, 458, 460, 461, 463, 464, 466, 469, 470, 471, 472, 475, 477, 479, 479]
```

2026-12-03 440 → 2027-01-01 479（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ccdd14eb359b` · [字段定义](../../DATASET.md)*
