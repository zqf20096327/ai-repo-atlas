# zhoujun94511/TestPilot-vue

⭐ 18 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/zhoujun94511/TestPilot-vue) · [官网](https://github.com/zhoujun94511/TestPilot-vue) · 个人维护 · 中文 README

**面向测试团队的 AI 测试用例生成与管理平台**

基于 Flask + Vue 3 的测试用例生成和管理平台：解析需求文档（TXT/DOC/PDF/Markdown），调用 LLM 生成测试用例，并用 SQLite + sqlite-vec + FTS5 构建的知识库做 RAG 增强检索（FTS5 关键词召回 + 向量精排两阶段），另含自研幻觉检测（模式匹配、逻辑分析、置信度评估）与可视化配置中心。面向软件测试工程师，减少手工编写用例工作量；README 未给出具体安装命令，操作文档单独提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 需求文档解析并自动生成测试用例（含负面用例与优先级分配）
- SQLite + sqlite-vec + FTS5 两阶段混合检索的 RAG 知识库
- 多维度幻觉检测与按置信度的自动处理策略
- 支持 OpenAI、Gemini、DeepSeek、Qwen、Claude、Ollama 等多模型

## 适用场景

- 上传需求文档自动生成测试用例初稿
- 把历史测试用例沉淀为可检索知识库辅助新用例生成
- 检测 AI 生成内容中的幻觉与逻辑问题
- 在 Web 界面统一管理模型配置与测试用例导出

## 场景标签

`文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L20: TestPilot 是一个的智能测试用例生成工具，基于大语言模型（LLM）技术，能够自动分析需求文档并生成高质量的测试用例。该工具集成了先进的幻觉检测系统，确保AI生成内容的准确性和可靠性，旨在提高软件测试效率，减少手工编写测试用
> L285: - **多模型支持**：支持OpenAI、Google Gemini、DeepSeek、Ollama等多种AI模型

## 星数曲线

```mermaid
xychart-beta
    title "zhoujun94511/TestPilot-vue 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-12", "2026-12-23"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-24 17 → 2026-12-23 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e83e26f6cfa1` · [字段定义](../../DATASET.md)*
