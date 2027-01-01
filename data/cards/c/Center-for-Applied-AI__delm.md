# Center-for-Applied-AI/delm

⭐ 14 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Center-for-Applied-AI/delm) · [官网](https://center-for-applied-ai.github.io/delm/) · 组织维护

**用语言模型从非结构化文本提取结构化数据的 Python 工具包**

DELM 提供一条可断点续跑的提取流水线：读取 TXT/HTML/MD/DOCX/PDF/CSV/Excel/Parquet/Feather 等格式，切分与相关性过滤后交由 LLM 提取，输出按 schema 校验并汇成表格，可对照标注评估。支持简单键值、嵌套对象与多 schema 三种定义方式，内置成本追踪、缓存、预算上限与并行批处理，实验管理器记录配置与日志。通过 pip 安装，另附供编码 agent 使用的 LLM 标注技能目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI、Anthropic、Google、Groq、Together AI、Fireworks AI 多种 LLM 服务
- 三种 schema 类型：简单键值、嵌套对象、多 schema 并行
- 自动成本追踪、缓存与预算上限，支持 OpenAI Batch API 半价提交大批任务
- 全流程 checkpoint，中断后可从断点恢复

## 适用场景

- 从大量文档/网页文本批量抽取结构化字段
- 给文本做 LLM 标注、分类并对照人工标签评估一致性
- 需要成本控制与断点续跑的大规模提取任务

## 场景标签

`文档解析` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: DELM is a Python toolkit for extracting structured data from unstructured text using language models.
> L17: - **Multiple LLM providers**: OpenAI, Anthropic, Google, Groq, Together AI, Fireworks AI
> L9:  Load → split → score → filter → extract with schema validation → evaluate, all checkpointed so interrupted runs res

## 星数曲线

```mermaid
xychart-beta
    title "Center-for-Applied-AI/delm 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8f763407dbc6` · [字段定义](../../DATASET.md)*
