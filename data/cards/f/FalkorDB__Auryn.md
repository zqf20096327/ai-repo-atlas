# FalkorDB/Auryn

⭐ 485 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/FalkorDB/Auryn) · [官网](https://falkordb.com/products/codegraph-auryn) · 组织维护

**把代码库建成代码图，供编码代理经 MCP 查询调用关系**

由 FalkorDB 开发的本地工具：将代码库索引为 FalkorDB 中的代码图（函数/类/端点及 CALLS、EXTENDS 等边），编码代理通过 MCP 服务器查询该图，获得带文件与行号引用的调用者、影响面与路径答案。auryn install 一条命令完成安装、注册 MCP 到检测到的代理并建图；支持 16 种语言，内嵌 FalkorDB 无需单独服务，默认收集除索引外不写其他位置。提供 quickstart 查看器可直接浏览图。README 给出 Django 上的对照测量数据。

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

- 将代码库索引为 FalkorDB 代码图，代理经 MCP 查询并获 file:line 引用
- 支持 16 种语言，本地运行，无账号、API key 与遥测
- auryn install 一步注册到 Claude Code/Codex/Cursor 等多个代理
- 提供 locate/related/path_between/impact_of_diff 等 MCP 工具与只读 Cypher

## 适用场景

- 改动共享函数前查谁在调用它、改动签名会波及哪里
- 合并 PR 前评估分支 diff 的影响范围
- 接手陌生代码库时追踪请求从端点到数据库的路径
- 多服务互相调用时跨仓库追踪调用链

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: Auryn builds a graph of your code, on your machine.
> L72: It then registers the `auryn` MCP server with every agent it detects (Claude Code, Codex, GitHub Copilot and Cursor

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/Auryn 星数(近 19 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-28"]
    y-axis "stars" 394 --> 493
    line [402, 403, 406, 445, 453, 455, 463, 468, 470, 474, 475, 477, 478, 480, 482, 483, 484, 485, 485]
```

2026-11-29 402 → 2026-12-28 485（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `c92059e3e0de` · [字段定义](../../DATASET.md)*
