# langstruct-ai/langstruct

⭐ 132 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/langstruct-ai/langstruct) · [官网](https://langstruct.dev) · 组织维护

**面向开发者：用 LLM 从任意文本提取结构化数据的 Python 库**

基于 DSPy 3.5.1 的 Python 库，通过示例或 Pydantic 模式定义字段，从发票、病历、合同等文本中提取类型化 JSON，输出附带置信度与字符级来源定位。DSPy 优化器（MIPROv2/GEPA）自动优化提示词；提供 refine 多候选择优、批量处理带指数退避重试、HTML 可视化与分块处理长文档。支持 RAG 双向场景：文档元数据提取与用户查询解析为过滤条件。不适用于实时场景和复杂合并单元格表格。MIT 许可，pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 DSPy 优化器（MIPROv2/GEPA）自动优化提示词，无需手工调 prompt
- 示例或 Pydantic 模式两种方式定义提取字段，输出类型化 JSON 与置信度
- 字符级来源追踪（span→原文位置），可用于引用系统与合规审计
- RAG 双向集成：文档元数据提取 + 用户查询解析为过滤条件

## 适用场景

- 从发票、收据、采购订单中批量提取字段
- 解析合同中的关键条款和日期
- 为 RAG 系统提取文档元数据并把查询解析成过滤器
- 结构化客户反馈与评论数据

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L8: **Extract structured data from any text – automatically optimized for any LLM**
> L23: - **Auto-optimizes prompts** – DSPy optimizers (MIPROv2, GEPA) do the tuning for you, learns from your examples
> L30: We built this because we got tired of writing extraction code over and over. The DSPy foundation means your extract

## 星数曲线

```mermaid
xychart-beta
    title "langstruct-ai/langstruct 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-11-15", "2026-11-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 129 --> 134
    line [130, 131, 132, 133, 132, 132]
```

2026-10-30 130 → 2026-12-22 132（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4850e0ffd2a7` · [字段定义](../../DATASET.md)*
