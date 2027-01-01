# tobocop2/lilbee

⭐ 76 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tobocop2/lilbee) · [官网](https://lilbee.sh) · 个人维护

**单文件本地 AI 引擎：跑本地模型并提供带引用的文件/网页搜索**

lilbee 将本地模型运行、混合检索、网络爬虫、文档读取、Wiki 生成与 MCP 服务器打包为一个可执行文件。指向本地文件夹后即可对文件、笔记、代码与已抓取网页提问，答案逐行/逐页标注来源，模型基于 llama.cpp 在本地 GPU/CPU 运行，支持 Metal/Vulkan/CUDA/ROCm 与多卡分配。面向希望在自有硬件上本地运行 AI 并检索私有资料的开发者与个人用户，当前处于活跃 beta 阶段，命令与磁盘格式可能变动。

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

- 单可执行文件集成模型运行、混合检索、爬虫、文档读取与 MCP 服务器
- 答案带行/页级引用，未命中库内内容时明确说明
- chat/embedding/vision/rerank 多任务跨多 GPU 协同分配，大模型可跨卡运行
- 以 llama.cpp 为推理后端，支持 Metal、Vulkan、CUDA、ROCm 及旧 CPU 构建

## 适用场景

- 在本地对个人文档、笔记和代码库提问并核查引用来源
- 把整个文档站抓取进本地库后离线检索
- 通过 MCP 让本地编码 agent 基于项目代码作答并给出 file:line 引用
- 在没有云依赖的消费级硬件上运行本地模型

## 场景标签

`RAG` `文档问答` `推理引擎` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L39: lilbee runs your models and puts them to work as a search engine you can talk to. It searches your files, notes, co
> L57: lilbee is built for consumer hardware and for people who don't want to babysit infrastructure. It isn't another mod
> L96: |**Agent server**|MCP for coding agents, plus an Anthropic- and OpenAI-style API|

## 星数曲线

```mermaid
xychart-beta
    title "tobocop2/lilbee 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 72 --> 77
    line [73, 74, 75, 76, 75, 74, 75, 76]
```

2026-12-02 73 → 2027-01-01 76（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4d30d2ef5bf2` · [字段定义](../../DATASET.md)*
