# nyxtron/paperless-aissist

⭐ 86 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nyxtron/paperless-aissist) · [官网](https://nyxtron.github.io/paperless-aissist/) · 个人维护

**为 Paperless-ngx 提供可控的 LLM 文档元数据处理与视觉 OCR**

以 Docker 容器运行的自托管服务，围绕 Paperless-ngx 提供逐步可控的 AI 文档处理：通过标签触发完整流水线或单步操作（标题生成、通讯人/类型/标签分类、自定义字段抽取、视觉 OCR、日期检测、文档对话）。文本与视觉模型分开配置，所有设置在 Web UI 中编辑并存于 SQLite，无需环境变量；带 Automation API 供 cron/Home Assistant 调用，处理失败的文档标记 ai-failed 后不再重试，Provider 宕机时保留触发标签待下次运行。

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

- 模块化标签工作流：ai-process 全流程或 ai-title/ai-ocr/ai-fields 单步触发
- 文本与视觉模型分别配置，可本地 Ollama 元数据 + 付费视觉模型组合
- Decision mode 按概率选择元数据，不确定时留空并标记待审
- Automation API 带 bearer token，支持从 cron、Home Assistant 触发

## 适用场景

- 自托管 Paperless-ngx 后自动生成文档标题与分类元数据
- 扫描件用视觉模型重新识别文字（Vision OCR）
- 通过 Home Assistant 自动化处理新归档文档
- 对任意文档进行对话式问答

## 场景标签

`OCR` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: Paperless-AIssist lets you decide exactly what runs on each document: tag it with `ai-process` for the full pipeline
> L92: ## LLM Providers

## 星数曲线

```mermaid
xychart-beta
    title "nyxtron/paperless-aissist 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-02", "2026-12-13", "2026-12-20"]
    y-axis "stars" 82 --> 87
    line [83, 84, 85, 86, 86]
```

2026-11-21 83 → 2026-12-20 86（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f3267eeb68e8` · [字段定义](../../DATASET.md)*
