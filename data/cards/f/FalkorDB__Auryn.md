# FalkorDB/Auryn

⭐ 484 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/FalkorDB/Auryn) · [官网](https://falkordb.com/products/codegraph-auryn) · 组织维护

**把代码库解析为 FalkorDB 代码图，供编码 agent 经 MCP 查询**

Auryn 将代码库解析为存入 FalkorDB 的代码图，节点包含函数、类型、表与端点及 CALLS/EXTENDS/DEPENDS_ON 等边；编码 agent 通过 MCP 工具遍历图，回答带文件与行号引用。提供快速体验（pip 安装后一条命令内嵌启动数据库并打开查看器）、增量重同步、跨仓库引用、语义搜索，以及记录测试覆盖并输出 diff 所需测试的 CLI。支持 18 种语言与 SQL/Oracle 活库，解析与嵌入默认本地运行，无托管服务与遥测；内嵌数据库仅支持 Apple-silicon macOS 与 glibc≥2.34 的 Linux，其余平台需远程后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将代码库构建为 FalkorDB 代码图，agent 经 MCP 以只读 Cypher 查询
- 提供 locate/related/path_between 等 8+ 个 MCP 工具，答案附 file:line 引用
- 增量重同步仅重新解析变更文件；支持跨仓库引用与跨语言调用链追踪
- 18 种语言加 SQL/Oracle 活库自动检测；解析与嵌入默认本地运行

## 适用场景

- 让编码 agent 回答谁调用这个函数、改动影响哪些代码等结构问题
- 在多个仓库间追踪跨语言调用链（TypeScript 到 C# 到 PL/SQL）
- 根据 diff 只运行需要的测试
- 本地查看与浏览代码调用图

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L6: Your agent traverses it over MCP and answers from real structure, with file and line citations, instead of grepping 
> L37:     A -- MCP tools --> M[Auryn]
> L43: 2. **Store.** The codegraph lives in FalkorDB, on your machine or a server you run.

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/Auryn 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 389 --> 492
    line [397, 400, 402, 403, 406, 445, 453, 455, 463, 468, 470, 474, 475, 477, 478, 480, 482, 483, 484]
```

2026-11-25 397 → 2026-12-24 484（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8f61afd8c20e` · [字段定义](../../DATASET.md)*
