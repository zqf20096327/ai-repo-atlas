# tobocop2/lilbee

⭐ 74 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tobocop2/lilbee) · [官网](https://lilbee.sh) · 个人维护

**单可执行文件的本地模型引擎，搜索自有文件并给引用答案**

lilbee 将本地 AI 栈打包为一个可执行文件：内置基于 llama.cpp 的模型运行器、混合检索+重排+逐行/逐页引用的搜索引擎、网页爬虫（整站存为 markdown 离线搜索）、120+ 文件类型读取器（含 OCR、300+ 语言按函数切分代码）、Wiki 生成器、MCP 服务器与 Anthropic/OpenAI 风格 API。聊天、嵌入、视觉、重排模型可跨多 GPU 协同放置，索引在每个 GPU 上运行嵌入副本。文件、索引与提问留在本机，无遥测；仅在配置 API key 时才联系云服务商。当前为活跃 beta，pip 需 --pre。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单可执行文件集成搜索、模型运行器、爬虫、文档读取、MCP 服务器与 HTTP API
- 多 GPU 调度：chat/embedding/vision/rerank 跨卡放置，索引负载均衡
- 每个答案引用到行或页，库里没有的内容会明说
- 提供 MS MARCO 检索基准（MRR@10 0.365）并支持 Metal/Vulkan/CUDA/ROCm

## 适用场景

- 对本地文件、笔记、代码提问并获得带引用的回答
- 把文档站爬入库中离线检索
- 在本地模型上启动编码 agent 并通过 MCP 接入搜索
- 在不联网的机器上使用私有 RAG 问答

## 场景标签

`RAG` `语义搜索` `文档问答` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L7:  The whole local AI stack in one executable: it runs and manages the models, and searches everything you own with th
> L39: lilbee runs your models and puts them to work as a search engine you can talk to. It searches your files, notes, co
> L59: - **Native speed underneath.** Models run in [llama.cpp] (C and C++). The index, the document reader, the crawler a

## 星数曲线

```mermaid
xychart-beta
    title "tobocop2/lilbee 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 71 --> 77
    line [72, 73, 74, 75, 76, 75, 74]
```

2026-11-25 72 → 2026-12-24 74（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `622bdb02dbd6` · [字段定义](../../DATASET.md)*
