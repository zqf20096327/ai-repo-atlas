# arcee-ai/arcee-python

⭐ 29 · Python · 推送 2026-12-21 · [GitHub](https://github.com/arcee-ai/arcee-python) · [官网](https://www.arcee.ai) · 组织维护

**Arcee 平台的 Python SDK 与 CLI：管理模型训练与生成**

Arcee 官方客户端，通过 Python SDK（import arcee）或终端 CLI（arcee 命令）连接 Arcee 平台，管理 CPT、SFT、DPO 与 Merge 模型。支持上传训练上下文文档、从 CSV 或 Hugging Face 数据集上传微调数据、发起 DALM（领域适配语言模型）训练，以及调用生成与文档检索接口。使用前需在 app.arcee.ai 获取 API key，可自定义平台 URL 与组织。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 CLI 与 Python SDK 两种方式连接 Arcee 平台
- 支持 CPT、SFT、DPO、Merge 模型的管理
- 上传上下文支持单文件、目录及组合上传
- DALM 生成与文档检索命令，检索结果可接入其他 LLM

## 适用场景

- 训练属于自己领域的 DALM 模型
- 上传文档与微调数据集到 Arcee 平台
- 通过 CLI 调用训练好的模型做文本生成与检索

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3: > The Arcee Python client allows you to manage CPT, SFT, DPO, and Merge models on the Arcee Platform.
> L5: This client may be used as a CLI by invoking `arcee` from the terminal, or as an SDK for programmatic use by `import
> L83: You can easily train and use your Domain-Adapted Language Model (DALM) with Arcee using the CLI. Follow these steps

## 星数曲线

```mermaid
xychart-beta
    title "arcee-ai/arcee-python 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-23 29 → 2026-12-24 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `043c5194111a` · [字段定义](../../DATASET.md)*
