# tobocop2/obsidian-lilbee

⭐ 14 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/tobocop2/obsidian-lilbee) · [官网](https://obsidian.lilbee.sh) · 个人维护

**Obsidian 插件：把笔记库变成可对话的本地自托管知识引擎**

lilbee 是一个 Obsidian 社区插件，在 Obsidian 内运行同名的本地服务端与模型栈：内置管理器自动下载服务器与模型（首次拉取数百 MB，模型每个数百 MB 至数 GB），把 vault 中的笔记、PDF、Office 文件、电子书、代码构建为可检索库，通过 RAG 回答问题并给出可点击回源行号的引用。也兼容已有的 Ollama、LM Studio 或云端模型作为后端。功能含网页爬取入库、自动生成 wiki（默认关闭）、长期记忆（默认关闭）、聊天历史与分叉。服务器、模型与索引均留在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置模型目录从 Hugging Face Hub 一键下载并本地运行，无需 Ollama
- RAG 回答带逐行引用，点击引用直达原文位置（Source Preview）
- 多 GPU 模型分配：聊天/嵌入/重排/视觉按角色部署，大模型可跨卡切分
- 网页爬取转存为 markdown 笔记，支持离线检索与引用

## 适用场景

- 对自己的笔记、PDF 和代码库提问并获得可核验出处的回答
- 把文档站点整站爬取存为离线 markdown 备份并在其上问答
- 从索引文档自动生成带引用的 wiki 知识库
- 让本地编码 agent 通过 lilbee 工具操作自己的知识库

## 场景标签

`文档问答` `知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L9:  The whole local AI stack for your vault. It downloads the models, runs them, and turns your notes into a search eng
> L69: This plugin points lilbee at your vault. A local model then reasons over your library with retrieval-augmented gene
> L53: - **Ask your vault in plain English.** Type a question and get an answer with citations that click straight back to

## 星数曲线

```mermaid
xychart-beta
    title "tobocop2/obsidian-lilbee 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-19", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-03 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `83c299a10b83` · [字段定义](../../DATASET.md)*
