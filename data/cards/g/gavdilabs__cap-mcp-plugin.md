# gavdilabs/cap-mcp-plugin

⭐ 61 · TypeScript · NOASSERTION · 推送 2026-11-16 · [GitHub](https://github.com/gavdilabs/cap-mcp-plugin) · 组织维护

**CAP 插件：把 SAP CAP 服务自动转成 MCP server**

面向 CAP (Cloud Application Programming) NodeJS 应用的插件，通过 @mcp 注解将 CAP OData 服务自动生成 MCP server 端点，暴露 resources（支持 OData v4 查询）、tools（函数/动作转换、可选实体包装工具）、prompts 与 elicitation 机制。要求 Node.js 18+、SAP CAP 10+、Express 5+，经 npm 安装后在 package.json 配置即可随 cds serve 启动，供 MCP 兼容 AI 客户端调用企业数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 @mcp 注解自动生成 MCP server 端点
- CAP 实体暴露为支持 OData v4 查询的 resources 与可执行 tools
- @mcp.omit 注解从 MCP 响应中过滤敏感字段
- tool elicitation 支持执行前用户确认与参数收集

## 适用场景

- 让 Claude 等 MCP 客户端用自然语言查询 CAP 业务数据
- 把 CAP 函数和动作转换为 AI agent 可调用的工具
- 通过注解控制敏感字段在 AI 输出中的暴露

## 场景标签

 · 领域:企业应用/AI 集成基础设施

## 证据(README 行号)

> L10: A CAP (Cloud Application Programming) plugin that automatically generates Model Context Protocol (MCP) servers from
> L11: Transform your CAP OData services into AI-accessible resources, tools, and prompts with minimal configuration.
> L88: This plugin transforms your annotated CAP services into a fully functional MCP server that can be consumed by any M

## 星数曲线

```mermaid
xychart-beta
    title "gavdilabs/cap-mcp-plugin 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-11-12 61 → 2026-12-11 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `baafa41e2dcb` · [字段定义](../../DATASET.md)*
