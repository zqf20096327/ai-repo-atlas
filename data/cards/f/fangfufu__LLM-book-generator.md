# fangfufu/LLM-book-generator

⭐ 46 · Python · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/fangfufu/LLM-book-generator) · 个人维护

**用 LLM Agent 团队生成完整书籍的 Python 工具**

围绕统一管道构建的 agentic 书籍生成器：由 Architect、Editorial Director、Writer/Reviser、Critic、Structuring & Publishing Planner 组成的自适应 Agent 团队，根据 main_topic 与 book_instructions 动态确定分类、文风、章节结构与版权姿态，输出小说、学术专著、教科书、传记等。基于 Pydantic AI 接入本地与云端 LLM，使用 Basic Memory（MCP）维护跨书共享知识图谱，支持 LaTeX 自愈审查循环、崩溃恢复检查点与零 LLM 重组装，最终产出可印刷的 .docx/.md。需要 Python>=3.13、uv 与一个 LLM endpoint。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五角色 Agent 团队统一管道，支持小说/学术专著/教材/传记等混合类型
- Basic Memory 知识图谱支撑跨书共享宇宙（续作/前传/平行线）与三层实体去重
- Pydantic AI 栈支持本地（llama.cpp/Ollama/LM Studio/vLLM）与多家云端 provider
- 崩溃恢复检查点与 --assemble-only 零 LLM 文档重组装

## 适用场景

- 用 LLM 从主题与写作指令生成整本书籍
- 在共享宇宙中创作系列小说并保持设定一致
- 生成含 LaTeX 公式与表格的教科书并输出可印刷 docx

## 场景标签

`AI 写作` `多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3: An agentic book generator built around a unified, domain-agnostic pipeline.
> L22: - **Pydantic AI LLM Stack (`pydantic-ai-slim`)**: Supports local (`llama.cpp`,
> L52: - Python >= 3.13 and `uv`

## 星数曲线

```mermaid
xychart-beta
    title "fangfufu/LLM-book-generator 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 43 --> 47
    line [44, 45, 46, 46]
```

2026-11-23 44 → 2026-12-22 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3f7c9dac8a16` · [字段定义](../../DATASET.md)*
