# syda-ai/syda

⭐ 151 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/syda-ai/syda) · [官网](https://python.syda.ai/) · 组织维护

**AI 生成带外键引用完整性的合成数据表与文档**

Syda 是一个 Python 库，用大语言模型生成合成数据：相关联的结构化表（CSV/JSON）以及由这些表填充的文档（PDF/HTML）。表结构可用 Python dict、YAML、JSON、SQLAlchemy 模型或已有数据库描述；生成时按依赖顺序排列表并校验每个外键指向真实父行。1.0 版新增 ScenarioEngine 跨表生成业务流程、内置参考数据的 ready-made 生成器（地址、ICD-10、IBAN 等）、MCP server 与自托管的 Syda Studio 网页应用（Docker Compose 启动）。提供 CLI 与按表/列的 token 成本报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 外键始终指向真实父行，每次运行后校验
- 多 Provider 支持：Claude、OpenAI、Azure OpenAI、Gemini、Grok 及 OpenAI 兼容 API
- MCP server 使 Claude Desktop、Cursor、Windsurf 等客户端可调用生成能力
- ready-made 生成器从捆绑参考数据填充地址、人员、ICD-10 等值

## 适用场景

- 为测试与演示生成不含真实客户记录的数据
- 从已有 SQLAlchemy 模型或数据库生成数据并写回
- 生成与表数据关联的产品目录、收据等 PDF/HTML 文档
- 医疗、银行等场景的研究与分析用合成数据

## 场景标签

 · 领域:数据工程/合成数据

## 证据(README 行号)

> L16: Syda generates realistic synthetic data with large language models: related
> L62: |**Multi-AI Provider**|No vendor lock-in|Anthropic Claude, OpenAI, Azure OpenAI, Google Gemini, xAI Grok, and any O
> L32: - **MCP server**: `pip install "syda[mcp]"` adds `syda-mcp`, so Claude Desktop, Cursor, Windsurf and other MCP clie

## 星数曲线

```mermaid
xychart-beta
    title "syda-ai/syda 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-15", "2026-12-16", "2027-01-01", "2027-01-02"]
    y-axis "stars" 147 --> 178
    line [176, 151, 149, 151, 151]
```

2026-12-04 176 → 2027-01-02 151（-25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `639ae2d60739` · [字段定义](../../DATASET.md)*
