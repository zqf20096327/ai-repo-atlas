# DweskZ/EcuDataMCP

⭐ 16 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/DweskZ/EcuDataMCP) · 个人维护

**将厄瓜多尔开放政府数据接入 AI 助手的 MCP 服务器**

基于 Model Context Protocol 的服务器，将厄瓜多尔多个官方数据源（Datos Abiertos CKAN、SRI、Gob.ec、SERCOP/OCDS、INEC、BCE、SGR 等）统一为一个可通过对话访问的接口。提供数据集搜索、CSV/JSON/Excel 等格式的内存预览、CKAN DataStore 查询等工具；兼容 Claude Desktop、ChatGPT、Cursor、Gemini CLI 等任意 MCP 客户端。公共数据源无需 API key，支持 stdio 与 HTTP 传输、Bearer 认证与限流。README 提示部分工具定义由 AI 生成，可能不完整或随官方数据源变动而失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接入 9 类厄瓜多尔官方数据源，无需 API key
- preview/query 工具支持 CSV/TSV、JSON/GeoJSON、Excel 及压缩文件的内存解析与 DataStore 查询
- 支持 stdio/HTTP 双传输、健康检查、结构化日志、Bearer 认证与速率限制
- 提供 PyPI 包（uvx）、Docker 镜像与 .mcpb 扩展多种运行方式

## 适用场景

- 用自然语言查询厄瓜多尔政府的税务、统计、招标等公开数据
- 记者和研究者跨机构交叉核对公共支出与反腐败数据
- 为需要厄瓜多尔背景数据的 AI agent 提供数据后端
- 机构聊天机器人接入实时官方数据回答政务流程问题

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: **Infraestructura abierta de datos públicos para Ecuador.** EcuDataMCP conecta asistentes de IA, investigadores, pe
> L13: Utiliza el Model Context Protocol (MCP) para que clientes compatibles como Claude, ChatGPT, Gemini y Cursor puedan 
> L43: - **Listo para producción**: Docker, health checks, logging estructurado, y un servidor HTTP Streamable compatible 

## 星数曲线

```mermaid
xychart-beta
    title "DweskZ/EcuDataMCP 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-19", "2026-12-30"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-01 14 → 2026-12-30 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d49e5483eec2` · [字段定义](../../DATASET.md)*
