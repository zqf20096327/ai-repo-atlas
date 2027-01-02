# kantord/SeaGOAT

⭐ 1,318 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/kantord/SeaGOAT) · [官网](https://kantord.github.io/SeaGOAT/) · 个人维护

**本地优先的语义代码搜索引擎，面向开发者在本地检索代码库**

SeaGOAT 是一个本地代码搜索工具，用向量嵌入实现代码库语义检索，同时集成 ripgrep 提供正则/关键词匹配。架构为本地 server 进程索引仓库，CLI（gt/seagoat 命令）查询；可配置远程自托管。默认不依赖第三方 API，使用 ChromaDB 与本地嵌入引擎。支持 YAML 全局/项目配置、.gitignore 遵循、远程 server 连接。硬编码支持 Python/C/C++/TypeScript/JavaScript/Go/Java 等十余种文本类文件格式。生成式搜索（--generative）为可选增强，默认经本地 Ollama，云厂商需主动开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于向量嵌入的本地语义代码搜索，默认不依赖远程 API
- 同时提供 ripgrep 正则/关键词匹配与 AI 语义匹配
- 本地 server 架构，支持自托管远程访问
- 可选 --generative 模式经 Ollama/OpenAI/MiniMax 增强

## 适用场景

- 在本地代码库中用自然语言查询代码位置
- 把 server 部署到远程机器供团队检索私有代码
- 用正则与语义混合方式查找代码实现

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: A code search engine for the AI age. SeaGOAT is a local search tool that
> L8: leverages vector embeddings to enable you to search your codebase semantically.
> L102: The `--generative` flag uses an LLM to enhance search results. By default it

## 星数曲线

```mermaid
xychart-beta
    title "kantord/SeaGOAT 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 1317 --> 1321
    line [1319, 1318, 1319, 1320, 1319, 1318, 1319, 1319]
```

2026-12-04 1,319 → 2027-01-02 1,319（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `79d2234becc8` · [字段定义](../../DATASET.md)*
