# jlee-ax/docpin

⭐ 12 · JavaScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/jlee-ax/docpin) · 个人维护 · 中文 README

**面向研究者的 PDF 论文问答 agent，答案可溯源到原文段落**

以 Codex 插件形式分发的研究工具：为每个问题构建研究计划，在当前文档或外部来源中查找证据，回答区分论文原文报告的内容与 DocPin 推断的内容。提供 Quick（文档问答与标注）、Evidence（前提核查与推导）、History（跨论文知识图谱溯源）三种模式；起草与独立审查使用同一版本来源，审查记录通过 SHA-256 哈希与答案文本关联。经 Pi 运行时调用用户关联的 OpenAI 账户模型，新装默认 GPT-6 Luna。需要 Docker Desktop；数据存本地目录，模型推理时会把问题、文档段落与页面图像发送给所选模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回答附带引用，可打开对应原文段落或图表核查
- 知识与关系沉淀为本地知识图谱，支持跨论文比较
- 起草后由独立语义审查与数学/科学审查复核，SHA-256 关联审查记录
- 轻量语言模型即可运行，无需单独嵌入模型或本地 GPU

## 适用场景

- 读论文时选中难懂段落询问术语含义与论证结构
- 比较不同研究对同一概念的定义与假设
- 检验某方法在新条件下结论是否仍然成立
- 沿知识图谱追溯跨论文的关系来源

## 场景标签

`文档问答` `知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L31: 1. DocPin is a Codex plugin for research with PDF documents. For each question, the agent identifies the premises a
> L32: 2. With a **lightweight language model**, DocPin can work through calculations a paper omits and identify the condi
> L159: **Pi** manages model calls and sessions. **DocPin** sets the inputs and tool permissions for each role. Drafting a

## 星数曲线

```mermaid
xychart-beta
    title "jlee-ax/docpin 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 13
    line [5, 6, 8, 10, 12, 12]
```

2026-12-14 5 → 2026-12-26 12（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `990468e6e245` · [字段定义](../../DATASET.md)*
