# ashanpicture-hue/narrowband

⭐ 48 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ashanpicture-hue/narrowband) · [官网](https://narrowband.us.ci) · 个人维护

**MCP stdio 代理：精简工具定义、限制超大响应，为 agent 省 token**

以 stdio MCP 代理形式部署在客户端与 MCP 服务器之间：精简工具 schema（去除 markdown 格式、样板描述、冗余属性说明，保留 must/never/requires 等约束句），并对超大 tools/call 文本与 JSON 响应按可配置 token 预算截断（错误、图片、资源项不截断）。提供 audit 子命令统计各 MCP 服务器的 token 消耗，wrap 子命令自动改写 mcp.json 并创建 .bak 备份，跳过非 stdio 的 url 服务器。通过 npx 运行，安全设计包括不经 shell 启动子进程、无网络调用与遥测、日志仅本地。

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

- audit 命令 10 秒统计 MCP 配置的每轮 token 消耗
- wrap 命令自动改写 mcp.json，创建 0600 备份
- schema 精简保留必需键、类型与约束句
- 响应按 token 预算截断并以 _narrowband 标注

## 适用场景

- 降低 Claude Desktop/Cursor 等客户端挂载多个 MCP 服务器的 token 开销
- 评估现有 MCP 配置浪费了多少 token
- 为超大响应的 MCP 服务器设置输出预算

## 场景标签

 · 领域:LLM 基础设施/MCP 工具链

## 证据(README 行号)

> L11: **Drop-in stdio MCP proxy that slims tool definitions and bounds oversized responses so AI agents spend tokens on t
> L125: - **No shell execution:** Spawns child MCP servers directly (`shell: false`), never through `/bin/sh` or `cmd.exe`

## 星数曲线

```mermaid
xychart-beta
    title "ashanpicture-hue/narrowband 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 15 --> 51
    line [18, 34, 46, 48]
```

2026-12-16 18 → 2026-12-19 48（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9341f85b54ec` · [字段定义](../../DATASET.md)*
