# joybro/obsidian-similar-notes

⭐ 109 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/joybro/obsidian-similar-notes) · 个人维护

**Obsidian 插件：在笔记底部显示语义相似笔记并提供语义搜索**

Obsidian 插件，打开笔记时在其底部展示语义相似笔记（编辑后几秒刷新），并支持按语义而非关键词搜索整个 vault；在编辑器中输入 `;;` 可按语义选取笔记并插入链接。嵌入模型可选：桌面端内置 Sentence Transformer（ONNX，约 90MB，经 Transformers.js/ONNX Runtime Web 本地运行，WebGPU 加速），也可配置 Ollama、任意 OpenAI 兼容 API、OpenRouter 或 Google Gemini；移动端默认走云 API。索引存储在设备本地 IndexedDB，不随同步工具迁移。另提供把相似笔记结果导出为 JSON 供外部 coding agent 复用的命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写笔记时实时刷新的相似笔记列表与 `;;` 语义插链
- 内置模型本地运行，无需 API key，笔记文本不出本机
- 支持 Ollama、OpenAI 兼容 API、OpenRouter、Gemini 多种嵌入后端
- 相似笔记结果可导出 JSON 供外部 agent 使用

## 适用场景

- 在 Obsidian 写作时自动发现没想起去找的相关笔记
- 用语义搜索替代关键词检索 vault
- 通过云 API 在移动端使用语义搜索
- 让 coding agent 复用插件的相似度检索结果

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Find semantically similar notes using AI. Choose local models for privacy or cloud APIs for flexibility.
> L21: - **Similar notes while you write**: notes you didn't think to look for show at the bottom of the note and in a sid
> L43: Supports any Sentence Transformer model from Hugging Face that ships ONNX weights. Local processing, no API keys re

## 星数曲线

```mermaid
xychart-beta
    title "joybro/obsidian-similar-notes 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 108 --> 110
    line [109, 109]
```

2026-12-01 109 → 2026-12-31 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0f0e41097dcd` · [字段定义](../../DATASET.md)*
