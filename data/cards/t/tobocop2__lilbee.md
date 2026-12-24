# tobocop2/lilbee

⭐ 74 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tobocop2/lilbee) · [官网](https://lilbee.sh) · 个人维护

**单可执行文件的本地 AI 栈：本地模型运行加可溯源个人搜索**

一个可执行文件打包本地 AI 全栈：内置 llama.cpp 模型运行器（Metal/Vulkan/CUDA/ROCm 构建）、跨多 GPU 的 chat/embedding/vision/rerank 调度、混合检索与逐行/逐页引用的回答、网页爬虫、120+ 文件类型读取器与 MCP 服务器（另提供 Anthropic/OpenAI 风格 API）。文件、索引与提问保留在本机，无遥测；仅在设置 API key 时联系云服务商。当前为活跃 beta，pip 安装需 --pre。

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

- 单可执行文件包含模型运行、RAG 检索、爬虫、MCP 服务器与 HTTP API
- 多 GPU 舰队调度：chat/embedding/vision/rerank 协同放置，索引在每张卡各跑一个嵌入器
- 回答带可点击引用，可跳转至源文件行或页码；库中无答案时明确说明
- 提供 MS MARCO 检索基准数据（MRR@10 0.365）与 100% 测试覆盖声明

## 适用场景

- 在本地 GPU 上给自己的文档、笔记和代码库搭可溯源的问答
- 用本地模型跑编码 agent，并通过 MCP 接入文件检索
- 把整个文档站爬进本地库离线搜索
- 无终端需求的用户通过 Obsidian 插件使用模型管理与搜索

## 场景标签

`RAG` `文档问答` `推理引擎` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7:  The whole local AI stack in one executable: it runs and manages the models, and searches everything you own with th
> L59: - **Native speed underneath.** Models run in [llama.cpp] (C and C++). The index, the document reader, the crawler a
> L94: |**Agent server**|MCP for coding agents, plus an Anthropic- and OpenAI-style API|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `dad942c147b2` · [字段定义](../../DATASET.md)*
