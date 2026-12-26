# foisalislambd/all-ai-provider-list

⭐ 15 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/foisalislambd/all-ai-provider-list) · 个人维护

**面向开发者的 AI/LLM 服务商目录与 MCP 查询服务器**

收录 721 个 AI/LLM 服务商与 8,759 个模型 ID 的数据目录，含 API base URL、环境变量、模型名、区域与免费档标记，按 16 个类别组织。附带 MCP 服务器（npx all-ai-provider-list-mcp）提供 13 个工具：模糊搜索、按模型查服务商、并排比较、推荐、生成客户端代码与 .env 行、在线端点检测等，可接入 Cursor、Claude Code、VS Code 等 MCP 客户端。数据从仓库 main 分支读取，支持离线快照。README 提示需对照官方文档确认端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 721 个服务商、8,759 个模型 ID 的结构化目录（JSON 数据）
- MCP 服务器提供 13 个工具（搜索/比较/推荐/端点检测）
- 生成 Python/Node/curl/LangChain/Vercel AI SDK 等客户端代码片段与 .env 行
- 支持本地数据目录与离线快照运行，无需 API key

## 适用场景

- 为项目查找支持某模型的服务商及接入方式
- 对比多个推理平台的模型覆盖与区域
- 让编码 Agent 通过 MCP 直接查询服务商配置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **721 providers** · 8,759 model IDs · API URLs, env vars, and model names in one place.
> L11: Ask your AI agent about any provider in this catalog. The MCP server (`all-ai-provider-list-mcp`) gives Cursor, Cla

## 星数曲线

```mermaid
xychart-beta
    title "foisalislambd/all-ai-provider-list 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-21", "2026-12-26"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-03 13 → 2026-12-26 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `22008b0980f0` · [字段定义](../../DATASET.md)*
