# tobocop2/lilbee

⭐ 75 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/tobocop2/lilbee) · [官网](https://lilbee.sh) · 个人维护

**单可执行文件的本地模型引擎：跑本地模型并对你的文件给出带引用的答案**

将模型运行器、混合检索引擎、网络爬虫、文档读取器、MCP 服务器整合为单个本地可执行文件：运行 GGUF 本地模型（llama.cpp 后端），索引用户文件、笔记、代码与爬取的网页，回答带行级/页级引用；支持 Metal/Vulkan/CUDA/ROCm 多 GPU 部署，chat、embedding、vision、rerank 联合调度。提供 TUI、CLI、HTTP API、Python 库与 Obsidian 插件。当前为 active beta，PyPI 每个版本均为 pre-release（pip 需 --pre），命令与磁盘格式可能变化。数据留在本机，无遥测；仅设置云端 API key 时联系云服务商。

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

- 单可执行文件包含模型运行器、搜索引擎、爬虫与 MCP 服务器
- 回答带来源引用，可点击定位到行或页
- 多 GPU：模型跨卡切分，索引时每卡运行一个 embedder
- MS MARCO 检索基准（MRR@10 0.365）公开发布

## 适用场景

- 在本地对文档、笔记与代码提问并获得带引用的答案
- 把文档站整站爬取到本地库后离线检索
- 让 coding agent 通过 MCP 连接本地模型与项目检索
- 在消费级多卡硬件上统一调度 chat/embedding/vision/rerank

## 场景标签

`RAG` `推理引擎` `知识库管理` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7:  The whole local AI stack in one executable: it runs and manages the models, and searches everything you own with th
> L39: lilbee runs your models and puts them to work as a search engine you can talk to. It searches your files, notes, co
> L94: |**Agent server**|MCP for coding agents, plus an Anthropic- and OpenAI-style API|

## 星数曲线

```mermaid
xychart-beta
    title "tobocop2/lilbee 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 70 --> 77
    line [71, 72, 73, 74, 75, 76, 75, 75]
```

2026-11-20 71 → 2026-12-19 75（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b97557cbebb4` · [字段定义](../../DATASET.md)*
