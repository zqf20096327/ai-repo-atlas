# GAIK-project/gaik-toolkit

⭐ 114 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/GAIK-project/gaik-toolkit) · [官网](https://gaik-project.github.io/gaik-toolkit/) · 组织维护

**面向企业的生成式 AI 知识管理组件与指南套件**

GAIK 项目下的 Python 组件与指南集合，覆盖从战略选择到可部署代码：文档解析、带引用溯源的结构化抽取、转录、pgvector 混合检索与 RAG、分类、报告撰写、Text-to-SQL agent、LLM 评测等，各组件以 pip extras 形式分发。提供 MCP 服务器供 coding agent 调用六种工具，以及把业务问题描述转成蓝图、BPMN 流程与可运行 PoC 的 Solution Wizard。另有实验性桌面应用，在本地运行解析、抽取、分类与转录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 服务器 gaik-mcp 提供解析/转录/抽取/分类/写入 Word 六种工具
- Solution Wizard 将业务问题描述生成蓝图、BPMN 与可运行 PoC
- 多 provider 配置：同一代码可在 Azure OpenAI、Google、Anthropic、LiteLLM 等后端运行
- 分层架构覆盖策略、需求、业务、实现、评测、安全合规与指南七层

## 适用场景

- 从 PDF、Word、扫描件和表格中抽取带引用溯源的结构化字段
- 用 pgvector 为组织文档库搭建混合检索与 RAG 问答
- 给编码 agent 接入 MCP 工具来处理文档与转录
- 按战略层框架为企业选择和评估 GenAI 用例

## 场景标签

`数据分析` `模型评测` `文档解析` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Components and guidance for building knowledge-centric generative AI solutions,
> L55: |🔎|**Search and RAG**: pgvector hybrid search, reranking, answers|`pg-vector-store`, `rag-workflow`|
> L109: Components take one provider config, so the same code runs on any supported provider.

## 星数曲线

```mermaid
xychart-beta
    title "GAIK-project/gaik-toolkit 星数(近 8 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-12"]
    y-axis "stars" 107 --> 115
    line [108, 109, 110, 111, 112, 113, 114, 114]
```

2026-11-15 108 → 2026-12-12 114（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6ed4a134930c` · [字段定义](../../DATASET.md)*
