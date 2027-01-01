# joybro/obsidian-similar-notes

⭐ 109 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/joybro/obsidian-similar-notes) · 个人维护

**Obsidian 插件：为笔记提供语义相似推荐与搜索**

Obsidian 插件，打开笔记时在底部显示语义相似的笔记并随编辑刷新，另提供快捷键唤起的语义搜索和编辑器内按语义插入链接（输入 ;;）。桌面端默认用内置嵌入模型本地运行，无需 API key；也可切换 Ollama、任何 OpenAI 兼容 API 或 Gemini。支持移动端（低内存设备默认走云端 API），索引存于本地 IndexedDB 且不跨设备同步。相似结果可导出 JSON 供外部 agent 复用。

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

- 内置嵌入模型本地运行，默认不发送笔记文本（Transformers.js + WebGPU/CPU 回退）
- 支持 Hugging Face 上带 ONNX 权重的任意 Sentence Transformer 模型
- 兼容 Ollama、OpenAI 兼容 API、Gemini 嵌入模型
- 相似结果可导出 JSON 供外部编码 agent 复用

## 适用场景

- 写作时自动发现库中相关笔记并插入链接
- 按含义而非关键词搜索整个 Obsidian 库
- 移动端配合云端 API 建立语义索引
- 让编码 agent 通过导出文件复用相似度搜索

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L1: # Similar Notes for Obsidian
> L3: When you open a note, similar notes appear at the bottom of it, and they refresh a few seconds after you edit.
> L5: It finds them by meaning, with a small AI model. On desktop the model runs on your computer, and no note text is sen

## 星数曲线

```mermaid
xychart-beta
    title "joybro/obsidian-similar-notes 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 108 --> 110
    line [109, 109]
```

2026-12-02 109 → 2027-01-01 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `255381e1bfb4` · [字段定义](../../DATASET.md)*
