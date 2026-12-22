# LexCraft-IT/mcp-legal-it

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/LexCraft-IT/mcp-legal-it) · [官网](https://lexcraft-it.github.io/mcp-legal-it/) · 组织维护

**面向意大利律师的 MCP 服务器：在 Claude 中直接查法条、算利息、做 GDPR 合规**

为意大利法律场景构建的 Model Context Protocol 服务器，附带 Claude 插件。向 Claude 提供 228 个工具，覆盖 34 个模块：从 Normattiva、EUR-Lex、Italgiure、CeRDEF 等官方来源读取现行法规与判例，生成利息、ISTAN 重估、律师费、继承税、IRPEF 等法律计算，产出 GDPR 隐私声明、DPIA 等合规文书，并通过 Legal Grounding Protocol 钩子校验每条引用法条是否经 cite_law() 核实。安装依赖 uv（自动管理 Python 3.12），服务器本地运行（stdio），Claude Desktop 的 Cowork 云代理不受支持，claude.ai 网页/移动端暂无连接器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 228 个法律工具，覆盖法规检索、判例搜索、法律计算与 GDPR 合规
- 法条来源为 Normattiva、EUR-Lex、Italgiure、CeRDEF 等官方数据库
- Legal Grounding Protocol 钩子核验每条引用法条的支持状态
- 23 个引导式 skill 工作流与 6 个 agent（如结构化法律意见书）

## 适用场景

- 在 Claude 中直接检索意大利现行法条与最高法院判例
- 计算法定利息、诉讼期限、律师费、遗产税等专业金额
- 生成隐私声明、DPIA、数据泄露评估等 GDPR 合规文书
- 批量生成催收诉讼文书 DOCX 模板

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L15: Un avvocato che usa Claude non dovrebbe cercare manualmente testi di legge, ricalcolare interessi o compilare infor
> L24: - **GDPR compliance** — informative, DPIA, DPA, registro trattamenti, data breach, sanzioni
> L43: ### Claude Desktop — file `.mcpb` (consigliato)

## 星数曲线

```mermaid
xychart-beta
    title "LexCraft-IT/mcp-legal-it 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 37, 37]
```

2026-11-23 33 → 2026-12-22 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8ee26baac572` · [字段定义](../../DATASET.md)*
