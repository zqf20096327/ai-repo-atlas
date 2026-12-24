# nyxtron/paperless-aissist

⭐ 86 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/nyxtron/paperless-aissist) · [官网](https://nyxtron.github.io/paperless-aissist/) · 个人维护

**为 Paperless-ngx 提供 LLM 文档元数据生成与视觉 OCR 的自托管服务**

以 Docker 服务形式部署，通过 Paperless-ngx 标签（如 ai-process、ai-title、ai-ocr）触发文档处理：从文本生成标题、往来方、文档类型、标签、日期与自定义字段，并对扫描件执行视觉 OCR 及可选纠错。文本模型与视觉模型可分开配置，如本地 Ollama 处理元数据、付费模型仅处理打了 OCR 标签的扫描件。提供决策模式（不确定结果进入人工复核）、可编辑提示词、Web UI、调度器、REST API 与 MCP server，界面支持英德双语与暗色模式。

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

- 标签触发式处理：ai-process 等标签可组合，处理后替换为 ai-processed/ai-failed
- 文本与视觉模型分离配置，元数据与 OCR 可用不同提供商
- 决策模式输出概率并在不确定时转人工复核
- 内置调度器、REST API 与 MCP server，Web UI 英德双语

## 适用场景

- 自托管 Paperless-ngx 时用本地 LLM 自动补全文档元数据
- 扫描件通过视觉模型做 OCR 并自动纠错
- 按文档类型定制提示词生成自定义字段
- 通过 Home Assistant 或 cron 接入自动化流程

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: AI document processing for Paperless-ngx that you control with tags. Tag a document with `ai-process` to give it a t
> L5: Text and vision models are set separately, so metadata can run on a local Ollama while a paid model reads only the s

## 星数曲线

```mermaid
xychart-beta
    title "nyxtron/paperless-aissist 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-13", "2026-12-24"]
    y-axis "stars" 83 --> 87
    line [84, 85, 86, 86]
```

2026-11-25 84 → 2026-12-24 86（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `55e0f0656c14` · [字段定义](../../DATASET.md)*
