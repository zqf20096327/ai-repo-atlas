# tobocop2/lilbee

⭐ 76 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tobocop2/lilbee) · [官网](https://lilbee.sh) · 个人维护

**单可执行文件的本地模型引擎，对自有文件做带引用的检索问答**

lilbee 将模型运行、混合检索、文档读取、网页爬虫、MCP 服务与 HTTP API 打包为一个本地可执行文件。用户指向文件夹后即可用自然语言提问，答案附到行/页级引用，并可爬取网站入库、在本地模型上启动编码代理（经 MCP 连接检索）。索引与问答默认留在本机、无遥测；仅在用户配置云 API key 时才访问云端。项目处于 active beta，安装需 --pre，命令与磁盘格式可能在版本间变化。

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

- 单一可执行文件包含搜索引擎、模型运行器、爬虫、文档读取与 MCP/API 服务
- 基于 llama.cpp 运行 GGUF 模型，提供 Metal/Vulkan/CUDA/ROCm 构建并支持多 GPU 分配
- 答案带行/页级引用，本地发布 MS MARCO 检索基准成绩
- 支持 Hugging Face 拉取模型、模型与 GPU 适配检查，及与已有 Ollama/LM Studio 模型互通

## 适用场景

- 在本地对自己的文档、笔记与代码做带引用的问答
- 离线保存并检索整个文档站
- 让编码代理连接本地模型的检索能力（MCP）
- 在消费级 GPU 上运行和管理本地模型

## 场景标签

`文档问答` `推理引擎` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7:  The whole local AI stack in one executable: it runs and manages the models, and searches everything you own with th
> L39: lilbee runs your models and puts them to work as a search engine you can talk to. It searches your files, notes, co
> L61: - **Native speed underneath.** Models run in [llama.cpp] (C and C++). The index, the document reader, the crawler a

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `1a9bcd79d8c6` · [字段定义](../../DATASET.md)*
