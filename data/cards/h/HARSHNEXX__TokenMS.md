# HARSHNEXX/TokenMS

⭐ 14 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/HARSHNEXX/TokenMS) · 个人维护

**本地 MCP 服务器：为 AI 编码代理压缩代码上下文、省 token**

以 Model Context Protocol 服务形式在本地运行，将代码仓库解析为 Tree-sitter AST 符号图并映射跨模块关系，用 Knapsack 优化在 token 预算内组装任务所需的类、函数与接口。检索融合 SQLite FTS5（BM25）、短语邻近 n-gram、Personalized PageRank 与本地 Model2Vec 向量嵌入，全程本地 CPU 运行，无需 API key 或云端依赖。提供 git clone 源码安装，通过配置 MCP 客户端（Cursor、Claude Desktop）接入，暴露 7 个核心工具及 outline/read 独立 CLI。支持 Python、TypeScript/JavaScript、Rust、Dart。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多语言 AST 解析与跨模块关系图谱（Tree-sitter）
- 混合检索：BM25 + PPR 图遍历 + 本地 CPU 向量嵌入
- 本地运行无需 API key，嵌入模型首次运行后完全离线
- 7 工具核心 MCP 接口与事务性 AST 批量编辑

## 适用场景

- 为编码代理提供按预算裁剪的任务上下文，减少整文件读取
- 在 Cursor / Claude Desktop 中接入本地代码检索服务
- 大型代码库中追踪跨模块依赖与 schema 变更

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: Protocol: MCP
> L39: **TMS** runs locally alongside your editor as a Model Context Protocol (MCP) service. It parses your repository int
> L83: ### Step 3: Configure your MCP client

## 星数曲线

```mermaid
xychart-beta
    title "HARSHNEXX/TokenMS 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2027-01-02"]
    y-axis "stars" 3 --> 15
    line [4, 10, 11, 12, 13, 14, 14]
```

2026-12-04 4 → 2027-01-02 14（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `aca8c6584655` · [字段定义](../../DATASET.md)*
