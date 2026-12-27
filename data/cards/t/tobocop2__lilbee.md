# tobocop2/lilbee

⭐ 74 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/tobocop2/lilbee) · [官网](https://lilbee.sh) · 个人维护

**单可执行文件的本地模型引擎，内置搜索与爬虫**

将模型运行、管理与检索整合为一个本地可执行文件：以 llama.cpp 运行 GGUF 模型，索引用户的文件、笔记、代码与爬取的网页，回答逐行/逐页引用出处。支持跨多 GPU 放置 chat/embedding/vision/rerank 模型，通过 MCP 与 Anthropic/OpenAI 风格 API 服务编码代理。提供 TUI/CLI/HTTP API/Python 库，另带 Obsidian 插件。当前处于活跃 beta，PyPI 版本均为 pre-release，命令与磁盘格式可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单可执行文件包含搜索引擎、模型运行器、爬虫、文档读取与 MCP 服务器
- chat/embedding/vision/rerank 跨多 GPU 协同放置，大模型可分片跨卡运行
- 回答带逐行/逐页引用，MS MARCO 检索基准 MRR@10 0.365
- 兼容已有 Ollama/LM Studio 模型并可作为其后端

## 适用场景

- 在消费级 GPU 上本地运行编码代理并检索代码库
- 把本地文档和爬取的网页变成可问答、可溯源的资料库
- 离线保存整站文档并检索
- 给支持 MCP 的代理提供带引用的本地检索层

## 场景标签

`RAG` `推理引擎` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7:  The whole local AI stack in one executable: it runs and manages the models, and searches everything you own with th
> L39: lilbee runs your models and puts them to work as a search engine you can talk to. It searches your files, notes, co
> L59: - **Native speed underneath.** Models run in [llama.cpp] (C and C++). The index, the document reader, the crawler a

## 星数曲线

```mermaid
xychart-beta
    title "tobocop2/lilbee 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-27"]
    y-axis "stars" 72 --> 77
    line [73, 74, 75, 76, 75, 74, 74]
```

2026-11-28 73 → 2026-12-27 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `5617b956d14b` · [字段定义](../../DATASET.md)*
