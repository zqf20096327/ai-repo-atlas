# KRLabsOrg/rulechef

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/KRLabsOrg/rulechef) · [官网](https://krlabsorg.github.io/rulechef/) · 组织维护

**用 LLM 从示例合成规则的 Python 库，推理期免 LLM**

RuleChef 从用户提供的标注示例出发，通过 LLM 合成 regex、Python 代码或 spaCy 模式规则，规则在本地运行，推理时无需任何 LLM 调用。支持抽取、NER、分类、转换四类任务，提供缓冲区批量学习、纠错反馈、增量补丁、观察模式（从已有 LLM 调用自动采集训练数据）、规则级 precision 报告与内置评估。pip 安装，附交互式 CLI 与 FastAPI+React Web UI。README 指出语义类型上 LLM 仍占优，规则定位为高精度层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从标注示例合成 regex/code/spaCy 规则，推理期无 LLM 调用
- synth="search" 提供无 LLM 调用的 beam search 规则合成
- 观察模式自动捕获 LLM 调用为训练数据（OpenAI 兼容客户端 monkey-patch）
- 可读规则报告与内置 entity-level P/R/F1 评估

## 适用场景

- 把高频 LLM 抽取/分类调用替换为本地确定性规则
- 法律文书 PII 匿名化等格式化实体抽取
- 从现有 LLM 调用日志中自动学习规则
- 在浏览器中上传数据、学习规则并纠正错误

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L23: RuleChef learns regex, Python code, and spaCy patterns from labeled examples using LLM-powered synthesis. You provi
> L316: Works with any OpenAI-compatible API (Groq, Together, Ollama, etc.) via the base URL prompt.

## 星数曲线

```mermaid
xychart-beta
    title "KRLabsOrg/rulechef 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-18", "2026-12-04", "2026-12-08"]
    y-axis "stars" 33 --> 40
    line [34, 35, 37, 38, 39, 39]
```

2026-11-08 34 → 2026-12-08 39（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `2b64c5cbf108` · [字段定义](../../DATASET.md)*
