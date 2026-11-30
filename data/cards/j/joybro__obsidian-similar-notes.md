# joybro/obsidian-similar-notes

⭐ 109 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/joybro/obsidian-similar-notes) · 个人维护

**Obsidian 插件：打开笔记时显示语义相似的笔记并支持语义搜索**

一款 Obsidian 社区插件，打开笔记时在底部与侧边栏显示语义相似的笔记，编辑后数秒自动刷新；提供按含义而非关键词检索 vault 的语义搜索，编辑器中输入 `;;` 可按含义选取笔记并插入链接。默认内置模型（Hugging Face Sentence Transformer 的 ONNX 版本）在本地运行，无需 API key，笔记文本不外发；也可切换 Ollama、任意 OpenAI 兼容 API 或 Google Gemini。索引本地存储于 IndexedDB，不随同步工具跨设备同步；移动端默认使用云 API 以避免内存不足导致崩溃。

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

- 打开笔记时自动显示相似笔记并随编辑刷新
- Cmd/Ctrl+Shift+O 语义搜索，`;;` 按含义插入链接
- 内置模型经 Transformers.js 本地运行，支持 WebGPU 加速与 CPU 回退
- 可导出相似笔记 JSON 供外部 coding agent 复用

## 适用场景

- 写作时在 Obsidian 中发现自己没想到去查的相似笔记
- 在大型 vault 中按含义而非关键词检索笔记
- 本地模型保持笔记内容不出电脑的隐私需求
- 让外部 agent 读取导出的 JSON 复用相似性搜索

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Find semantically similar notes using AI. Choose local models for privacy or cloud APIs for flexibility.
> L21: - **Similar notes while you write**: notes you didn't think to look for show at the bottom of the note and in a sid
> L24: - **Private by default on desktop**: the built-in model runs on your computer, with no API key and no note text lea

## 星数曲线

```mermaid
xychart-beta
    title "joybro/obsidian-similar-notes 星数(近 2 点)"
    x-axis ["2026-10-28", "2026-11-30"]
    y-axis "stars" 108 --> 110
    line [109, 109]
```

2026-10-28 109 → 2026-11-30 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b78b1723fb10` · [字段定义](../../DATASET.md)*
