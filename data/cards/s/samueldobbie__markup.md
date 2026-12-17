# samueldobbie/markup

⭐ 271 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/samueldobbie/markup) · [官网](https://getmarkup.com) · 个人维护

**面向 NLP/ML 工作者的 AI 辅助文本标注工具**

网页版文本标注工具，将非结构化文档转为 NER 等任务所需的结构化标注。用户标注时模型在线预测并建议实体、属性与文档级标注，可接受或拒绝；提供 UMLS、SNOMED-CT、ICD-10 等本体接入及自定义本体上传，并基于机器学习建议概念映射。不调用托管模型，每个工作区指向用户自己的 OpenAI Chat Completions 兼容 HTTP 端点；需本地运行 Supabase，前端用 pnpm 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预测式标注：标注过程中模型建议实体与属性
- 内置 UMLS/SNOMED-CT/ICD-10 等本体接入与自定义本体上传
- 自定义 AI 端点遵循 OpenAI Chat Completions 协议，支持本地服务器
- Dockerfile 部署，前端与 API 同进程服务

## 适用场景

- 为命名实体识别任务标注非结构化文本
- 利用本体映射做医学概念的术语标准化
- 搭建团队自有的数据标注工作区

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: Markup is an online annotation tool that can be used to transform unstructured documents into structured formats for
> L7: - **Predictive annotation** - Markup's machine learning-powered predictive annotation feature suggests complex annot
> L31: Markup does not call a Markup-hosted model. Each workspace points at **your** HTTP API. That API must speak the Ope

## 星数曲线

```mermaid
xychart-beta
    title "samueldobbie/markup 星数(近 2 点)"
    x-axis ["2026-11-18", "2026-12-17"]
    y-axis "stars" 270 --> 272
    line [271, 271]
```

2026-11-18 271 → 2026-12-17 271（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `acea181c6ced` · [字段定义](../../DATASET.md)*
