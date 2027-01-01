# tempalg1n/tekla-mcp-server

⭐ 12 · C# · MIT · 推送 2026-12-30 · [GitHub](https://github.com/tempalg1n/tekla-mcp-server) · 个人维护

**让 AI 助手读取并安全编辑 Tekla Structures 模型的 MCP 服务器**

以 C#/.NET 原生实现的 Model Context Protocol 服务器，通过 Tekla Open API 连接 Tekla Structures（2021–2026），向 Claude、Codex、Cursor 等 MCP 客户端暴露 150 个工具、分 7 个工具集，覆盖模型查询分析、几何读取、视图/图纸截图、批量文件导出导入、构件/钢筋/螺栓/图纸编辑及沙箱化 C# 脚本。写入默认预览（apply=false）、支持只读模式、模型路径锁定与 UDA 审计标记；按 Tekla 版本分发预编译 Windows ZIP，另提供跨平台 net8.0 mock 服务器供无 Tekla 环境测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 150 个工具分 7 个工具集：查询分析、建模、钢筋、图纸、脚本、可视化等
- 安全机制：默认预览写入、只读模式（66 个只读工具）、expectedModelPath 锁定与 MCP_ORIGIN 审计
- 针对 400k+ 构件模型的流式/分页查询与批量文件交换工具
- 按 Tekla 版本提供预编译 Windows ZIP，含 net8.0 mock 服务器用于 CI 与本地测试

## 适用场景

- 让 AI 助手查询和统计 Tekla 模型中的构件、重量与属性
- 通过对话安全地在生产模型上创建/修改构件、钢筋与图纸
- 在不安装 Tekla 的机器上用 mock 服务器做 CI 或本地测试

## 场景标签

 · 领域:BIM/CAD 工具与 AI 集成

## 证据(README 行号)

> L5: **Native C# (.NET) Model Context Protocol (MCP) server for Tekla Structures (2021–2026).**
> L48:     A["AI assistant<br/>Claude · Codex · Cursor"] -- "MCP over stdio" --> S["Tekla MCP Server<br/>150 tools"]
> L122: 150 tools in seven toolsets. `TEKLA_MCP_TOOLSETS` can serve fewer of them, and

## 星数曲线

```mermaid
xychart-beta
    title "tempalg1n/tekla-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-31 12 → 2027-01-01 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f6eb69a4b200` · [字段定义](../../DATASET.md)*
