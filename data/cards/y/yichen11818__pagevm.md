# yichen11818/pagevm

⭐ 7 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/yichen11818/pagevm) · [官网](https://yichen11818.github.io/pagevm/) · 个人维护 · 中文 README

**为 LLM/Agent 提供零分块零向量无损知识索引的 Rust 工具与 MCP 服务器**

用 Rust 实现的 FM-Index 知识引擎：将代码库、文档、规格文件压缩为小于原文（实测 38.6%–45.7%）的 .pvm 索引，支持无损导出还原、微秒级精确子串/符号/未分词 CJK 搜索、按标题树与代码符号切分的结构化页面挂载（token 预算 + LRU 驱逐）、逐字引用校验（伪造引用标记 UNVERIFIED）。摄入阶段零 LLM API 调用。提供单二进制安装、Docker 镜像与含 17 个工具的 stdio MCP 服务器，面向需要可验证上下文管理的 Agent 场景；对口语化/近义检索不适用，README 建议与稠密向量混合使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无损 FM-Index 压缩至原文约 39–46%，可 100% 字节还原
- O(|pattern|) 微秒级精确搜索，含未分词 CJK 短语
- 17 个 MCP 工具与内置 stdio MCP 服务器（单二进制）
- 逐字引用校验与 MemR³ 证据-缺口状态机（retrieve→page_in→record_evidence→evict→answer）

## 适用场景

- 为编码/研究 Agent 提供按 token 预算挂载的知识页与精确符号检索
- 在离线/边缘/容器环境分发自包含知识包（无向量库、无嵌入模型）
- 校验 Agent 引用是否逐字存在于原文，防止编造引用
- 结构化文档（RFC、法务合规规格、手册）的整页检索，避免分块切断表格与代码块

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **Virtual Memory for LLMs — Zero-Chunk, Zero-Vector Knowledge Engine**
> L53: - **Working-Memory Pager & Context GC (`RAM`)**: Mount intact pages (`doc.md#p4`) under a strict token budget with 
> L120: |Built-in MCP Server + Web Inspector|Varies|No|External|No|**Yes (1 binary)**|

## 星数曲线

```mermaid
xychart-beta
    title "yichen11818/pagevm 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 3 --> 8
    line [4, 5, 6, 7, 7]
```

2026-12-10 4 → 2026-12-21 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 low · 依据 README sha `aa53744f978d` · [字段定义](../../DATASET.md)*
