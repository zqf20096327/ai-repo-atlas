# erikhoward/azure-fhir-mcp-server

⭐ 19 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/erikhoward/azure-fhir-mcp-server) · 个人维护

**面向 AI 客户端的 Azure 医疗 FHIR 数据 MCP 服务器**

为 Azure Health Data Services FHIR 实现的 MCP 服务器，向支持 MCP 的 AI 客户端提供标准化接口，使其可对 Azure FHIR 服务器执行医疗数据操作。提供 search_fhir 搜索工具与 fhir:// 资源协议访问（Patient/Observation/Medication 等）。支持 stdio 与 HTTP 两种传输方式；HTTP 模式强制配置 FastMCP Azure OAuth 代理，默认走 Azure AD 客户端凭据流，另提供 OAuth On-Behalf-Of 流程的 Azure 应用注册配置步骤。需 Python 3.13+ 与 uv。README 声明非微软官方产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 工具与资源协议提供 FHIR 搜索与资源读取
- 支持 stdio 与 HTTP 传输，HTTP 强制 Azure OAuth 代理
- 提供客户端凭据流与 OAuth On-Behalf-Of 两种认证方式
- 通过环境变量表配置 fhirUrl、tenantId 等 14 项参数

## 适用场景

- 让 Claude Desktop 查询所在机构的 Azure FHIR 患者与观察数据
- 以服务到服务方式接入 Azure Health Data Services
- 通过 MCP 标准接口为医疗场景 agent 提供数据操作工具

## 场景标签

 · 领域:医疗数据/AI 工具接入

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server implementation for Azure Health Data Services FHIR (Fast Healthcare Interopera
> L101: * `search_fhir` - Search for FHIR resources based on a dictionary of search parameters
> L72: - With `HTTP_TRANSPORT=true` and `USE_FAST_MCP_OAUTH_PROXY=true`, the server starts the HTTP endpoint and FastMCP e

## 星数曲线

```mermaid
xychart-beta
    title "erikhoward/azure-fhir-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-09"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-06 19 → 2026-12-09 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `33b5fe0704c1` · [字段定义](../../DATASET.md)*
