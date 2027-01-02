# pandex-io/pandex-mcp

⭐ 4 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/pandex-io/pandex-mcp) · [官网](https://docs.pandex.io) · 组织维护

**为 AI agent 提供官方法律文本与判例的 MCP 服务**

Pandex MCP 是一个只读远程 MCP 服务器（六个工具），将 25 个国家与欧盟的官方法律法规（含历史版本）及法院判决以带来源的段落形式提供给 AI agent。接入方式覆盖 Claude Code、claude.ai/桌面端、Cursor、Windsurf、VS Code、Zed 等客户端，也可直接调用 HTTP API。免费 key 每天 50 次请求，另有付费方案；覆盖范围按数据源公开并标注缺失部分；法律文本版权归出版机构，服务声明不构成法律意见。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个只读 MCP 工具：search、get_document、get_outline、get_citations、get_changes、list_sources
- 25 个国家及欧盟共 2440 万份文档，含法律历史版本与引用关系
- 支持按条文引用（如 art. 6:162 BW、ECLI）与语义检索
- 每源公开覆盖范围清单，标注缺失内容

## 适用场景

- 在 Claude 等 agent 中查询某法条原文及其历史版本
- 查找引用某判例的判决
- 追踪某法典自某年份以来的条文变更

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Official law for AI agents: legislation with its past versions and court decisions, collected directly from the inst
> L7: - **Server:** `https://api.pandex.io/mcp` (streamable HTTP, six read-only tools)
> L9: - **Held today:** 25 countries and the European Union, 24.4 million documents: the United States, Brazil, France, Au

## 星数曲线

```mermaid
xychart-beta
    title "pandex-io/pandex-mcp 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bf7774444b80` · [字段定义](../../DATASET.md)*
