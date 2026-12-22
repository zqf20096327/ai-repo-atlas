# AlirezaMehrara/note_map

⭐ 36 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/AlirezaMehrara/note_map) · 个人维护

**本地笔记问答应用：索引文档并与笔记对话**

本地运行的 Web 应用，索引用户选择的文件夹后支持以带来源引用的方式问答。读取 TXT、Markdown、RST、CSV、PDF 与 DOCX 文件，采用语义加关键词的混合检索，嵌入由 FastEmbed 在本地 CPU 上生成。LLM 部分通过任意 OpenAI 兼容 API 服务器接入，地址与 key 在设置中配置。首次同步下载嵌入模型；索引含文件文本与 API key 以未加密方式存于 SQLite；另有 PyQt 旧版保留在 v1-legacy 标签。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 TXT/Markdown/RST/CSV/PDF/DOCX 六种格式
- 语义+关键词混合检索，处理波斯语拼写变体
- 嵌入本地 CPU 运行（FastEmbed），LLM 走任意 OpenAI 兼容服务器
- 可精确选择参与对话的文件或全库提问

## 适用场景

- 在本地对自己的笔记和文档进行带来源的问答
- 按文件夹/分类/主题浏览并检索个人知识库
- 对不想被索引的文件设置忽略列表

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: Chat with your own notes and documents. NoteMap is a small local web app that indexes the folders you choose and ans
> L12: - Embeddings run locally on CPU with FastEmbed
> L35: NoteMap expects an OpenAI-compatible API at `http://localhost:8888/v1`. Change the address and API key in **Setting

## 星数曲线

```mermaid
xychart-beta
    title "AlirezaMehrara/note_map 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-23 36 → 2026-12-22 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a45dbc90c742` · [字段定义](../../DATASET.md)*
