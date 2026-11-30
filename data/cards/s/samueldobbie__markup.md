# samueldobbie/markup

⭐ 271 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/samueldobbie/markup) · [官网](https://getmarkup.com) · 个人维护

**面向 NLP/ML 工作者的 AI 辅助文档标注工具**

Web 端标注工具，把非结构化文档转换为 NLP/ML 任务所需的结构化数据，面向做命名实体识别等任务的数据标注者。标注过程中调用模型给出实体、属性与文档级标注建议，支持接受或驳回；内置 UMLS、SNOMED-CT、ICD-10 等本体访问并可上传自定义本体做概念映射。安装需克隆仓库、pnpm 安装依赖并启动 Supabase 后端；AI 建议通过配置指向 OpenAI Chat Completions 兼容的 HTTP API 使用，服务端由用户提供。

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

- 机器学习驱动的预测性标注，边标注边给出实体与属性建议
- 集成 UMLS、SNOMED-CT、ICD-10 等本体并支持上传自定义本体
- 自定义 AI 端点：任何 OpenAI Chat Completions 协议的 HTTP API（含本地服务）均可接入
- 模型列表从供应商端点实时拉取，无需更新工具即可使用新模型

## 适用场景

- 为命名实体识别任务标注非结构化文本
- 借助模型建议提升标注效率并做本体概念映射
- 接入本地 OpenAI 兼容服务做私有化标注

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: Markup is an online annotation tool that can be used to transform unstructured documents into structured formats for
> L27: To use AI suggestions, open a workspace, click **Configure AI**, and pick Claude or OpenAI (or **Custom** for a loc

## 星数曲线

```mermaid
xychart-beta
    title "samueldobbie/markup 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-30"]
    y-axis "stars" 269 --> 272
    line [270, 271, 270, 271, 271]
```

2026-10-28 270 → 2026-11-30 271（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `a2c6ab4360c6` · [字段定义](../../DATASET.md)*
