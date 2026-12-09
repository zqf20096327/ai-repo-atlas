# Alqudimi/DocuMind

⭐ 18 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Alqudimi/DocuMind) · 个人维护

**从源码自动生成代码文档的开发者工具**

DocuMind 从源代码自动生成文档：用 tree-sitter 解析代码，基于 transformers 模型（CodeT5+-220M、Phi-1.5B）生成函数与类的 docstring，支持 Google Style Docstrings 与 JSDoc 模板，语言覆盖 Python 与 JavaScript/TypeScript。提供 CLI（模型下载/加载、分析、生成、质量评估）与本地 FastAPI + React Web 界面（localhost:8000）。质量评估按覆盖率、完整性、清晰度、一致性四项指标输出报告。自定义模型 DocuMind 标注为开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 CodeT5+-220M / Phi-1.5B 模型自动生成 docstring
- tree-sitter 解析，支持 Python 与 JavaScript/TypeScript
- CLI 与本地 Web 界面（FastAPI + React）两种使用方式
- 文档质量评估：覆盖率/完整性/清晰度/一致性

## 适用场景

- 为 Python/JS 项目批量补齐函数与类的文档字符串
- 按 Google Style / JSDoc 模板统一团队文档风格
- 评估现有代码库的文档质量并输出 JSON 报告

## 场景标签

 · 领域:开发者工具/代码分析

## 证据(README 行号)

> L3: DocuMind هو أداة ذكية ومتكاملة لتوليد التوثيق البرمجي تلقائياً من الأكواد المصدرية، مما يساعد المطورين على إنشاء توث
> L7: - **توليد تلقائي للـ Docstrings**: توليد توثيق تلقائي للدوال والكلاسات
> L13: - **نماذج ذكية**: استخدام نماذج الذكاء الاصطناعي لتوليد توثيق عالي الجودة

## 星数曲线

```mermaid
xychart-beta
    title "Alqudimi/DocuMind 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-09"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-04 18 → 2026-12-09 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0afe9251c242` · [字段定义](../../DATASET.md)*
