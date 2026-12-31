# lightonai/next-plaid

⭐ 637 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/lightonai/next-plaid) · [官网](https://lightonai.github.io/next-plaid/) · 组织维护

**本地多向量检索引擎与终端语义代码搜索工具**

包含两部分：NextPlaid 是本地优先的多向量检索数据库，提供 REST API、内置 ONNX 编码、内存映射索引、乘积量化（2/4-bit）、增量更新与基于 SQLite 的元数据预过滤；ColGREP 是构建其上的终端语义代码搜索工具，将正则过滤与语义排序结合，单 Rust 二进制运行，代码不出本机。面向需要代码检索与通用检索服务的开发者。Agent 模式需一次性下载 2.5GB 本地模型，可代替大模型执行搜索并返回精确代码行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ColGREP 正则过滤+语义排序，本地单二进制运行
- Agent 模式：本地 2B 搜索模型调用 colgrep 并返回精确代码行
- NextPlaid 内存映射索引、量化压缩、增量更新与元数据预过滤
- 支持 Claude Code/OpenCode/Codex/Copilot/Hermes 五种 agent 集成

## 适用场景

- 在终端对本地代码库做语义搜索
- 让编码 agent 复用 colgrep 检索而不消耗主模型上下文
- 自托管多向量检索 API 服务文档/文本检索

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L14: Semantic code search for your terminal and your coding agents. Searches combine regex filtering with semantic ranki
> L129: A local-first multi-vector database with a REST API. It's what powers ColGREP under the hood, but it's a general-p
> L131: - **Built-in encoding.** Pass text, get results. Ships with ONNX Runtime for ColBERT models, no external inference

## 星数曲线

```mermaid
xychart-beta
    title "lightonai/next-plaid 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 624 --> 638
    line [625, 626, 627, 628, 629, 632, 633, 634, 635, 636, 637]
```

2026-12-01 625 → 2026-12-31 637（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3531a28ce660` · [字段定义](../../DATASET.md)*
