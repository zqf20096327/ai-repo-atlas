# GAIK-project/gaik-toolkit

⭐ 111 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/GAIK-project/gaik-toolkit) · [官网](https://gaik-project.github.io/gaik-toolkit/) · 组织维护

**面向企业的生成式 AI 知识管理工具包：组件+指南+评估**

GAIK 项目下的 Python 工具包，为构建知识中心型 GenAI 解决方案提供可复用组件与分层指南。软件组件覆盖文档解析、带引用溯源的结构化抽取、转录、pgvector 混合检索 RAG、分类、报告撰写、Text-to-SQL、语音合成与 LLM 评估，各组件以 pip extras 形式分发；另含 MCP 服务器（六种工具供 agent 调用）、Solution Configuration Wizard（从业务描述生成蓝图/BPMN/POC/文档）与实验性桌面应用。组件接受统一 provider 配置，Azure OpenAI 为默认。面向缺乏技术能力的中小企业与开发团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化抽取附每个值的引用溯源（source-tracing）
- MCP 服务器提供文档解析、转录、抽取、分类等六种 agent 工具
- Solution Wizard 从业务描述生成 blueprint、BPMN 工作流与可运行 POC
- 多 provider 配置：Azure/OpenAI/Google/Anthropic/LiteLLM/OpenAI 兼容服务器

## 适用场景

- 从业务文档、录音、视频中抽取结构化知识并保留证据引用
- 用 pgvector 混合检索搭建企业内部知识问答
- 生成带逐句引用的业务报告与销售提案
- 让编码 agent 通过 MCP 服务器调用文档解析与抽取能力

## 场景标签

`数据分析` `语音合成` `文档解析` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Components and guidance for building knowledge-centric generative AI solutions,
> L56: |🔎|**Search and RAG**: pgvector hybrid search, reranking, answers|`pg-vector-store`, `rag-workflow`|
> L182: |**Implementation Layer**|Solution development either via no-code or code-based approach, integration, and monitor

## 星数曲线

```mermaid
xychart-beta
    title "GAIK-project/gaik-toolkit 星数(近 5 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-28"]
    y-axis "stars" 107 --> 112
    line [108, 109, 110, 111, 111]
```

2026-11-15 108 → 2026-11-28 111（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `7eae522673c6` · [字段定义](../../DATASET.md)*
