# ashanpicture-hue/narrowband

⭐ 64 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ashanpicture-hue/narrowband) · [官网](https://narrowband.us.ci) · 组织维护

**MCP 代理：为 AI 客户端精简工具定义并限制超大响应**

以 stdio 代理形式（@narrowband/proxy）夹在 MCP 客户端与服务器之间：精简工具 schema、按需延迟加载工具、为超大响应设置上限，目标是降低 agent 的 token 消耗。无需改动代码，支持 wrap 现有 mcp.json 并可用 unwrap 还原，提供 audit 命令测量各服务器的 upfront token 占用。自带基准测试（69 工具、5 服务器），面向团队提供付费审计服务。README 给出 Cursor、Windsurf、VS Code、Cline、n8n 的接入配置片段。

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

- 精简 MCP 工具定义、按需加载工具、限制超大响应
- wrap/unwrap 直接包裹现有 mcp.json，无需改代码
- audit 命令测量每个服务器的 upfront token 占用
- 声明不执行 shell、无遥测、错误与媒体响应不截断

## 适用场景

- 为 Cursor/Windsurf 等客户端的 MCP 服务器降低 token 开销
- 接入大量 MCP 工具后排查响应过大与 token 浪费
- 团队上线前评估 MCP 配置的 token 成本

## 场景标签

 · 领域:LLM 基础设施/MCP 工具链

## 证据(README 行号)

> L7: A drop-in MCP proxy (`@narrowband/proxy`) that slims tool definitions, loads tools on demand and caps oversized resp
> L29: Full usage, configuration and client snippets: packages/proxy/README.md.

## 星数曲线

```mermaid
xychart-beta
    title "ashanpicture-hue/narrowband 星数(近 12 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 14 --> 68
    line [18, 34, 46, 48, 55, 56, 60, 59, 61, 63, 64, 64]
```

2026-12-16 18 → 2026-12-31 64（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a2c9efe193cd` · [字段定义](../../DATASET.md)*
