# DevnorsAI/devnors-data-mcp

⭐ 1,047 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/DevnorsAI/devnors-data-mcp) · [官网](https://data.devnors.com/docs/sdk) · 组织维护 · 中文 README

**MCP Server：让 AI Agent 用一个 API Key 调用中国法律/企业/科研等数据**

基于 FastMCP 的 MCP 服务器，将裁判文书、法律法规、企业工商与风险、关键词指数、快递、HS 编码、论文/专利/学者检索、招投标与高考等 API 封装为约 48 个 MCP 工具，供 MCP 客户端中的 AI 助手发现能力、查看参数并调用。支持远程 Streamable HTTP（推荐，无需本地 Python）与本地 stdio（pip 安装）两种接入方式，使用 Devnors Data API Key 鉴权，调用按 units 计费，错误以结构化 code 返回并区分可重试性。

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

- 约 48 个 MCP 工具覆盖法律、企业、内容、科研、外贸、快递等数据域
- 支持远程 Streamable HTTP 与本地 stdio 两种接入方式
- list_capabilities 用于发现能力与必填参数，错误码结构化且标注 retryable
- 可重试的 429/5xx 由底层 Python SDK 带退避重试

## 适用场景

- 在 Claude Desktop/Cursor 等 MCP 客户端中检索中国裁判文书与现行法规
- 尽调场景查询企业工商信息、行政处罚与经营异常记录
- 外贸场景按产品名称查询 HS 编码及税率与申报要素
- 科研场景检索论文、专利与学者信息

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L8: Devnors Data MCP helps your assistant discover available capabilities, inspect
> L10: APIs with your Devnors Data API Key.
> L141: |`list_capabilities`|Discover live domain/type, filters, fields, examples, errors|

## 星数曲线

```mermaid
xychart-beta
    title "DevnorsAI/devnors-data-mcp 星数(近 10 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 965 --> 1054
    line [972, 978, 988, 994, 997, 1002, 1024, 1028, 1047, 1047]
```

2026-12-23 972 → 2027-01-02 1,047（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8e5bce8d8afc` · [字段定义](../../DATASET.md)*
