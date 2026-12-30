# agentfront/mcp-from-openapi

⭐ 14 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/agentfront/mcp-from-openapi) · [官网](https://www.npmjs.com/package/mcp-from-openapi) · 组织维护

**面向开发者的 OpenAPI 规格转 MCP 工具定义库**

TypeScript 库，将 Swagger 2.0 与 OpenAPI 3.0/3.1/3.2 规格转换为 MCP（Model Context Protocol）工具定义。核心机制包括参数冲突自动消解与显式请求构建器（buildHttpRequest 按 OpenAPI 序列化规则组装请求）、按 Claude/OpenAI/Gemini 客户端输出各自可接受的 schema、token 预算报告与工具集评分，以及 $ref 解析时的 SSRF 防护。要求 Node.js >= 22.19，通过 npm/yarn/pnpm 安装，Apache 2.0 许可。未包含运行界面，以库形式供集成使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Swagger 2.0 与 OpenAPI 3.0/3.1/3.2 规格转换，含版本规则校验与诊断记录
- 按 claude/openai/gemini/strict 四种目标输出客户端兼容的 schema
- 内置请求构建器，覆盖 OpenAPI 完整参数序列化规则
- $ref 解析默认屏蔽内网 IP、localhost 与云元数据端点的 SSRF 风险

## 适用场景

- 把已有 REST API 的 OpenAPI 规格批量暴露为 MCP 工具供 agent 调用
- 为不同 LLM 客户端生成各自可接受的工具 schema
- 转换不受信任的第三方 OpenAPI 规格时启用安全默认配置

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Convert Swagger 2.0 and OpenAPI 3.0, 3.1 and 3.2 specifications into MCP tool definitions with automatic parameter
> L43: - **Client Compatibility Targets** -- `target: 'claude' | 'openai' | 'gemini' | 'strict'` emits schemas each client

## 星数曲线

```mermaid
xychart-beta
    title "agentfront/mcp-from-openapi 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-25", "2026-12-30"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-01 12 → 2026-12-30 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `06aea0f5d323` · [字段定义](../../DATASET.md)*
