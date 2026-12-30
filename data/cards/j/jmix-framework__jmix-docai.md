# jmix-framework/jmix-docai

⭐ 15 · Java · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/jmix-framework/jmix-docai) · [官网](https://demo.jmix.io/docai/) · 组织维护

**面向开发者的 Jmix 文档管理系统参考应用，内置 AI 功能**

基于 Jmix 3.1 构建的参考级文档管理系统，演示如何在 Jmix 上开发文档管理并加入 AI 功能：文件夹树与权限继承、版本与预览、全文检索与按语义检索（向量索引由 OpenSearch 2.17 提供）。AI 功能经 Spring AI 接入，默认 OpenAI，涵盖从文件自动填写文档卡片、单文档问答、跨文档讨论、全库 RAG 助手与语义搜索。需 Java 21 与 Docker，AI 功能另需 OpenAI 密钥及 Jmix Enterprise 订阅凭据方可构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fill with AI：从文件读取并填写文档类型、字段、日期与标签
- AI assistant 基于语义检索（RAG）回答全库问题并附引用与链接
- 语义搜索与全文检索（PDF/DOC/XLS 等格式文本）并存
- AI 以提问者权限运行，无权文档不读取不展示

## 适用场景

- 作为示例克隆学习如何在 Jmix 上构建企业文档系统
- 评估在文档管理中加入 AI 填卡、问答与语义搜索的实现方式
- 本地运行多语言演示数据体验 RAG 助手与语义检索

## 场景标签

`文档问答` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L11: Jmix DocAI is a reference document management system with AI, built on Jmix 3.1. It shows developers how to build a
> L44: - The AI assistant in the main menu: questions about all documents, with retrieval by meaning (RAG)
> L55: The AI features run on Spring AI, with OpenAI by default, and work with the rights of the person who asks: the AI n

## 星数曲线

```mermaid
xychart-beta
    title "jmix-framework/jmix-docai 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-06", "2026-12-30"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-01 13 → 2026-12-30 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1b34f3418ec8` · [字段定义](../../DATASET.md)*
