# tobocop2/lilbee

⭐ 74 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/tobocop2/lilbee) · [官网](https://lilbee.sh) · 个人维护

**本地 AI 一体化引擎：单可执行文件运行模型并检索你的文件**

将模型运行器、混合检索引擎、网页爬虫、文档读取与 MCP 服务集成于单一本地可执行文件：索引本机文件、笔记、代码与抓取的网页，回答附带精确到行/页的引用，并可将本地模型接入编程 agent。基于 llama.cpp 与 Rust 组件编译为原生二进制，提供 Metal/Vulkan/CUDA/ROCm 构建。当前处于公开 beta，PyPI 安装需 --pre 标志，命令与磁盘格式可能在版本间变动。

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

- 单可执行文件包含搜索引擎、模型运行器、爬虫、文档读取与 MCP 服务
- 多 GPU 协同：chat/embedding/vision/rerank 跨卡放置，索引按卡分布
- 回答附带行/页级引用，可点击打开原文，库中无答案时明确说明
- 覆盖 MS MARCO（8.8M 段落）检索基准并公开 MRR@10 分数

## 适用场景

- 在本地对自己的文档与笔记提问并获得带引用的回答
- 把编程 agent 指向本地模型与项目代码，替代云端 API
- 爬取整个文档站点后离线检索
- 在消费级硬件（含多卡、纯 CPU）上运行本地 AI 栈

## 场景标签

`RAG` `文档问答` `语义搜索` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L7:  The whole local AI stack in one executable: it runs and manages the models, and searches everything you own with th
> L39: lilbee runs your models and puts them to work as a search engine you can talk to. It searches your files, notes, co
> L59: - **Native speed underneath.** Models run in [llama.cpp] (C and C++). The index, the document reader, the crawler a

## 星数曲线

```mermaid
xychart-beta
    title "tobocop2/lilbee 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 72 --> 77
    line [73, 74, 75, 76, 75, 74, 74]
```

2026-11-27 73 → 2026-12-26 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `13b698173a10` · [字段定义](../../DATASET.md)*
