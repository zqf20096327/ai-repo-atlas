# nyxtron/paperless-aissist

⭐ 85 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/nyxtron/paperless-aissist) · [官网](https://nyxtron.github.io/paperless-aissist/) · 个人维护

**为 Paperless-ngx 提供 AI 元数据处理与视觉 OCR 的自托管工具**

面向 Paperless-ngx 用户的自托管辅助应用：通过标签（ai-process/ai-title/ai-ocr/ai-fields 等）触发 LLM 流水线，完成标题生成、通讯员/类型/标签分类、自定义字段提取与视觉 OCR。文本与视觉模型可分别配置，元数据可走本地 Ollama，OCR 可走付费视觉模型；全部提示词、模型与设置通过 Web UI 管理，配置存于 SQLite，提供 Automation API 供 cron/Home Assistant 调用。依赖 Docker 部署，需另备 Paperless-ngx 实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模块化标签工作流，可按步骤单独触发或全流水线运行
- 文本与视觉模型独立配置，支持本地 Ollama 与云端 API 混搭
- 决策模式输出概率并对不确定结果打审查标签
- Automation API 支持 cron、Home Assistant 与自定义脚本触发

## 适用场景

- 给自托管 Paperless-ngx 文档库自动生成标题与分类元数据
- 用本地模型处理日常元数据，仅对扫描件调用云端视觉 OCR
- 通过 Home Assistant 自动化处理新扫描文档
- 对文档内容进行问答检索

## 场景标签

`工作流自动化` `OCR` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L3: AI document processing for Paperless-ngx that you control, step by step.
> L7: Run metadata cheaply on local Ollama and reserve a paid vision model for the documents you tag for OCR — text and vi
> L94: The provider is selected per-model in Settings. Ollama runs locally; OpenAI, Grok, and OpenRouter require an API ke

## 星数曲线

```mermaid
xychart-beta
    title "nyxtron/paperless-aissist 星数(近 8 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-22", "2026-12-02", "2026-12-03"]
    y-axis "stars" 77 --> 86
    line [79, 78, 81, 82, 83, 84, 85, 85]
```

2026-10-31 79 → 2026-12-03 85（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b8cfdcb89e70` · [字段定义](../../DATASET.md)*
