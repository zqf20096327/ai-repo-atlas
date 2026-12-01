# NVIDIA/sphinx-llm

⭐ 50 · Python · Apache-2.0 · 推送 2026-11-18 · [GitHub](https://github.com/NVIDIA/sphinx-llm) · [官网](https://sphinx-llm.readthedocs.io) · 组织维护

**为 Sphinx 文档生成 LLM 可消费输出与构建期内容的扩展**

面向 Sphinx 文档作者的扩展集合，分两类：一类按 llms.txt v2 标准在构建时额外生成 Markdown 页面与 llms.txt 索引，供 LLM 与 agent 检索项目文档，并支持 HTML 头部 discovery 元数据、嵌套索引、human/agent 受众标签与并行构建等配置；另一类在 Sphinx 构建过程中调用 LLM 生成静态内容（如页面摘要，需 OpenAI 兼容端点与 API key）。通过 pip 安装，仅支持 HTML 类 builder，不提供文档内交互式聊天服务。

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

- 按 llms.txt v2 标准生成索引、逐页 Markdown 与可选 llms-full.txt
- append/replace/auto 三种 Markdown URL 布局与 HTML discovery 元数据
- human/agent 受众标签配合 Sphinx only 指令区分内容
- 构建期可调用 OpenAI 兼容端点生成页面摘要

## 适用场景

- 让项目文档被 LLM 与 agent 更好地索引和引用
- 在文档构建时用 LLM 批量生成静态页面描述
- 为人类读者与 agent 读者输出不同的文档内容

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: The `sphinx-llm` package includes a collection of
> L8: - **Enabling LLMs and agents to consume your docs** - Produces additional build
> L12: - **Leveraging LLMs to generate content dynamically during the Sphinx build** -

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/sphinx-llm 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-30", "2026-12-01"]
    y-axis "stars" 44 --> 51
    line [46, 48, 45, 49, 50, 50]
```

2026-10-29 46 → 2026-12-01 50（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `40e0911bc78a` · [字段定义](../../DATASET.md)*
