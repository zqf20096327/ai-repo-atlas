# tobocop2/lilbee

⭐ 74 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/tobocop2/lilbee) · [官网](https://lilbee.sh) · 个人维护

**单文件本地模型引擎：管理本地模型并对其文件、代码与爬取网页做带引用的搜索**

lilbee 将本地模型运行与检索整合为单一可执行文件：内置模型管理器（浏览/拉取 Hugging Face 模型，llama.cpp 引擎，Metal/Vulkan/CUDA/ROCm 构建）、混合检索与重排管线、网页爬虫、120+ 文件类型阅读器与 OCR、MCP 服务器及 Anthropic/OpenAI 风格 API。答案逐行/逐页给出引用，文件与索引留在本机，无遥测。当前为 active beta，PyPI 发布均为 pre-release，需 --pre 安装，命令与磁盘格式可能在版本间变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一可执行文件包含搜索引擎、模型运行器、爬虫、MCP 服务器与 HTTP API
- 多 GPU 调度：chat/embedding/vision/rerank 跨所有显卡分配，超大模型可跨卡运行
- 每个回答给出可点击引用，定位到源文件行或页
- MS MARCO（8.8M 段落）上公布检索管线 MRR@10 0.365

## 适用场景

- 在本地硬件上对我的文件、笔记和代码提问并获得带出处的答案
- 把整个文档站点爬取进本地库后离线搜索
- 让编码 agent 通过 MCP 接入本地模型的检索能力
- 在一台机器的多块 GPU 上调度运行本地模型

## 场景标签

`RAG` `文档问答` `语义搜索` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7:  The whole local AI stack in one executable: it runs and manages the models, and searches everything you own with th
> L39: lilbee runs your models and puts them to work as a search engine you can talk to. It searches your files, notes, co
> L55: lilbee is built for consumer hardware and for people who don't want to babysit infrastructure. It isn't another mod

## 星数曲线

```mermaid
xychart-beta
    title "tobocop2/lilbee 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-04"]
    y-axis "stars" 65 --> 75
    line [66, 67, 66, 70, 71, 72, 73, 74, 74]
```

2026-11-01 66 → 2026-12-04 74（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bc86b25bfd33` · [字段定义](../../DATASET.md)*
