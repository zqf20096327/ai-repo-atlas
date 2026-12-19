# ashanpicture-hue/narrowband

⭐ 55 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ashanpicture-hue/narrowband) · [官网](https://narrowband.us.ci) · 个人维护

**MCP 工具的 stdio 代理：精简 schema 并限制超大响应以省 token**

以 stdio MCP 代理形式接入现有 MCP 客户端：读取 mcp 配置后包一层代理，剥离工具定义中的 markdown 格式、样板文本与冗余属性描述，保留约束句（must/never/requires），并对超大 tools/call 文本与 JSON 响应按可配置 token 预算截断（附 _narrowband 标记）。提供 audit 命令统计当前配置每轮消耗的 token。仅支持 stdio 传输，自动跳过 url 型服务器；子进程不经 shell 启动，无网络调用与遥测。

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

- 10 秒审计命令统计各 MCP 服务器的 token 消耗与节省比例
- 自动包装现有 mcp.json，生成 0600 权限的 .bak 备份
- 截断时输出 _narrowband 标记，且不截断错误、image、resource 响应
- 无 shell 执行、无网络调用、日志仅留本地

## 适用场景

- Claude Desktop/Claude Code 中 MCP 工具定义占用 token 过多时接入精简
- Cursor、Windsurf、VS Code、Cline、n8n 等 MCP 客户端复用同一代理
- 接入前先审计现有 MCP 配置的 token 开销

## 场景标签

 · 领域:LLM 基础设施/MCP 工具链

## 证据(README 行号)

> L11: **Drop-in stdio MCP proxy that slims tool definitions and bounds oversized responses so AI agents spend tokens on t
> L58: Wrap any existing `mcp.json` automatically (creates a `0600` `.bak` backup and skips non-stdio `url` servers):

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `48d4fad7e235` · [字段定义](../../DATASET.md)*
