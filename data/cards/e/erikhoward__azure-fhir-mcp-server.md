# erikhoward/azure-fhir-mcp-server

⭐ 19 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/erikhoward/azure-fhir-mcp-server) · 个人维护

**面向 MCP 客户端接入 Azure FHIR 医疗数据的服务器**

Azure Health Data Services FHIR 的 Model Context Protocol 服务器实现，通过 MCP 工具向 MCP 客户端提供 FHIR 资源的搜索等数据操作，并通过资源协议开放 Patient、Observation、Medication 等标准 FHIR 资源。支持 stdio 与 HTTP 两种传输方式；HTTP 模式强制经 FastMCP OAuth 代理执行 Azure AD 客户端凭据或 on-behalf-of 认证，并含 Host/Origin 校验、重定向 URI 白名单等安全配置。需 Python 3.13+ 与 uv，配置经 mcp.json 环境变量完成。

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

- 提供 search_fhir 等 MCP 工具进行 FHIR 资源搜索
- 通过 fhir:// 资源协议访问 Patient/Observation/Medication 等标准 FHIR 资源
- 支持 stdio 与 HTTP 传输，HTTP 强制 Azure OAuth 代理认证
- 内置 DNS 重绑定防护与客户端重定向 URI 白名单

## 适用场景

- 让 Claude Desktop 等 MCP 客户端查询 Azure FHIR 中的患者与诊疗数据
- 在服务间认证场景下以客户端凭据流访问医疗数据服务
- 为医疗数据接入配置带 OAuth on-behalf-of 流程的 MCP 服务器

## 场景标签

 · 领域:医疗数据集成/MCP 基础设施

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server implementation for Azure Health Data Services FHIR (Fast Healthcare Interopera
> L111: * `search_fhir` - Search for FHIR resources based on a dictionary of search parameters
> L95: |`HTTP_TRANSPORT`|Serve MCP over HTTP. Startup fails unless the OAuth proxy is configured (or the localhost opt-in 

## 星数曲线

```mermaid
xychart-beta
    title "erikhoward/azure-fhir-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-24"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-06 19 → 2026-12-24 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `290e2d444478` · [字段定义](../../DATASET.md)*
