# ashanpicture-hue/narrowband

⭐ 67 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ashanpicture-hue/narrowband) · [官网](https://narrowband.us.ci) · 组织维护

**面向 MCP 客户端的 stdio 代理：精简工具 schema、裁剪超长响应**

以 `@narrowband/proxy` 形式运行的 drop-in MCP stdio 代理，面向使用 MCP 客户端的开发者：精简工具定义、按需加载工具（--lazy）、封顶过大响应，无需改动代码、不采集遥测。提供 wrap/unwrap 命令包装现有 mcp.json 并保留备份，audit 命令统计各服务器的预载 token 开销。README 给出 Cursor、Windsurf、VS Code、Cline、n8n 的配置片段；开发侧用 pnpm 构建与测试。自述基准（69 工具、5 服务器）显示精简后预载 token 减少 43%，--lazy 模式减少 94%。另宣传面向团队的 $99 审计服务。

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

- drop-in 代理：npx 一条命令包装现有 MCP 服务器，无需代码改动
- 工具定义精简与 --lazy 按需加载，降低预载 token 消耗
- audit 命令测量当前 mcp.json 的预载 token 开销
- 安全设计：不经 shell 派生子进程、无遥测、错误/图片/资源响应不截断

## 适用场景

- 我的 MCP 客户端上下文被大量工具定义占满，想减少 token 开销
- 某个 MCP 工具返回响应过大，需要封顶处理
- 不改各服务器代码的情况下统一瘦身多个 MCP 服务器

## 场景标签

 · 领域:LLM 基础设施/MCP 工具链

## 证据(README 行号)

> L7: A drop-in MCP proxy (`@narrowband/proxy`) that slims tool definitions, loads tools on demand and caps oversized resp
> L9: In our benchmark (69 tools, 5 servers): 43% fewer upfront tokens from slimming, 94% fewer with `--lazy`. $99 audit f

## 星数曲线

```mermaid
xychart-beta
    title "ashanpicture-hue/narrowband 星数(近 13 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 69
    line [18, 34, 46, 48, 55, 56, 60, 59, 61, 63, 64, 65, 65]
```

2026-12-16 18 → 2027-01-02 65（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `655088274f9e` · [字段定义](../../DATASET.md)*
