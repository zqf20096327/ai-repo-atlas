# joybro/obsidian-similar-notes

⭐ 109 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/joybro/obsidian-similar-notes) · 个人维护

**Obsidian 插件：在笔记底部按语义显示相似笔记**

面向 Obsidian 用户的语义相似笔记与语义检索插件：打开笔记时在底部及侧栏显示语义相似的笔记，编辑后数秒刷新；提供按意义而非关键词检索整个 vault 的语义搜索命令，并支持在编辑器中输入 ;; 按语义选取笔记插入链接。桌面端默认内置小型嵌入模型本地运行（约 90 MB，首次自动下载），无需 API key；也可切换 Ollama、OpenAI 兼容 API 或 Gemini 嵌入。索引存储在各设备的 IndexedDB，不随文件同步工具跨设备同步。支持 iOS/Android 与桌面平台，移动端默认走 OpenAI provider。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Sentence Transformer（ONNX）模型本地推理，WebGPU 加速并自动回退 CPU
- 支持 Ollama、任意 OpenAI 兼容 API、OpenRouter、Gemini 多种嵌入来源
- 相似结果可导出 JSON 供外部 agent 复用相似性搜索
- 无遥测，内置模型路径下笔记文本不外发

## 适用场景

- 写作时在笔记底部自动发现 vault 内相关的旧笔记
- 按语义而非关键词检索整库笔记
- 通过 ;; 快捷插入指向相关笔记的链接
- 让外部 coding agent 调用插件的相似性搜索结果

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: When you open a note, similar notes appear at the bottom of it, and they refresh a few seconds after you edit.
> L24: - **Private by default on desktop**: the built-in model runs on your computer, with no API key and no note text lea
> L25: - **Or bring your own model**: Ollama (desktop), any OpenAI-compatible API, or Google Gemini

## 星数曲线

```mermaid
xychart-beta
    title "joybro/obsidian-similar-notes 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 108 --> 110
    line [109, 109]
```

2026-12-03 109 → 2027-01-02 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a3c132689690` · [字段定义](../../DATASET.md)*
