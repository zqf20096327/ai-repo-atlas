# MHKhan50/multilingual-translation-agents

⭐ 9 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/MHKhan50/multilingual-translation-agents) · 个人维护

**本地多智能体翻译与语言学习工作台，支持乌尔都语**

基于 Streamlit 的本地多智能体翻译应用：翻译草稿依次经过独立审校、修订、语域与文化语境、语法改进、语言辅导等智能体步骤，并支持 Markdown 报告导出。推理通过本地 Ollama 运行（默认 qwen2.5:7b），未配置云端 LLM API。v0.2 附带基于 FLORES+ 的成对评测，实测发现自审步骤在两个小模型上均未提升 chrF++，应用中保留初稿与终稿对照展示；另含开源 MT 模型数字保真度的真实数据研究。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 多智能体流水线：草稿→审校→修订→语域→语法→辅导，初稿与终稿并排展示
- 本地 Ollama 推理，未配置云端 LLM API
- v0.2 提供基于 FLORES+ 100 句对的 chrF++ 成对评测与已提交的结果摘要
- 另含 OPUS-MT 模型数字保真度研究脚本与 Kaggle CPU 笔记本

## 适用场景

- 本地运行的多语言翻译，包括乌尔都语
- 语言学习中获得语法讲解与辅导
- 研究小模型自审步骤是否真正提升翻译质量

## 场景标签

`多智能体` `模型评测` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L7: A local-first, multi-agent translation, communication and language-learning workspace.
> L11: - Separate agents for register/cultural context, grammar improvement, language tutoring and independent quality rev
> L30: listed errors; skipped when there are none) → Register & Context → Grammar Coach → Language Tutor.

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/multilingual-translation-agents 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2027-01-02 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `276adad087ee` · [字段定义](../../DATASET.md)*
