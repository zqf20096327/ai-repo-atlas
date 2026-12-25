# ashanpicture-hue/narrowband

⭐ 61 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ashanpicture-hue/narrowband) · [官网](https://narrowband.us.ci) · 个人维护

**MCP 代理：压缩工具 schema 并限制超长响应，节省 token**

以 stdio 方式插入现有 MCP 客户端与服务器之间的代理（npm 包 @narrowband/proxy）：对 tools/list 返回的工具 schema 做瘦身，对 tools/call 的超大响应设置上限，使 agent 的 token 花在任务而非工具描述上。提供 wrap 命令改写现有 mcp.json（保留备份，unwrap 可还原）、audit 命令测量每个服务器的 token 开销。README 声明无 shell 执行、无网络调用与遥测、离线运行，错误与图片/资源项不做截断；MIT 许可，README 未说明开发语言细节以外的限制。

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

- 对 tools/list schema 瘦身、对 tools/call 超大响应设上限
- wrap 命令改写现有 mcp.json（备份保留，unwrap 可还原），audit 命令测量 token 开销
- 声明 100% 离线：无 shell 执行、无网络调用与遥测
- isError 响应、image 与 resource 项不截断，直接透传

## 适用场景

- 为 Cursor/Windsurf/VS Code/Cline 等客户端的 MCP 服务器接入瘦身代理
- 审计现有 mcp.json 中每个服务器的 token 开销
- 减少多工具服务器场景下的上下文 token 消耗

## 场景标签

 · 领域:LLM 基础设施/MCP 工具链

## 证据(README 行号)

> L7: A drop-in stdio MCP proxy (`@narrowband/proxy`) that slims `tools/list` schemas and bounds oversized `tools/call` re
> L18: npx @narrowband/proxy wrap ~/.cursor/mcp.json

## 星数曲线

```mermaid
xychart-beta
    title "ashanpicture-hue/narrowband 星数(近 10 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14 --> 65
    line [18, 34, 46, 48, 55, 56, 60, 59, 61, 61]
```

2026-12-16 18 → 2026-12-25 61（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `797b9b3a15df` · [字段定义](../../DATASET.md)*
