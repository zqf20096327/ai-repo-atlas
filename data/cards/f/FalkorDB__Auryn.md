# FalkorDB/Auryn

⭐ 486 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/FalkorDB/Auryn) · [官网](https://falkordb.com/products/codegraph-auryn) · 组织维护

**把代码库建成 FalkorDB 代码图，供编码 agent 经 MCP 查询调用关系**

Auryn 将本地代码仓库索引为 FalkorDB 中的代码图（函数、类、端点及调用/继承边），通过 MCP 服务器暴露 locate、related、path_between、run_cypher 等工具供编码 agent 查询，回答带 file:line 引用；支持 16 种语言，可在提交/保存时增量刷新图，可选采集 Git 历史与 GitHub 元数据。本地运行，无需账号、API key 或遥测；本地嵌入数据库仅支持 Apple Silicon macOS 与 glibc ≥2.34 的 Linux，其他平台需指向远程 FalkorDB。面向经常使用编码 agent 处理跨文件、跨仓库结构问题的开发者。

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

- 将仓库构建为 FalkorDB 代码图，agent 经 MCP 查询并返回 file:line 引用
- 提供 locate/related/path_between/impact_of_diff 等图查询工具，语义搜索默认开启
- auryn install 一次注册到 Claude Code、Codex、Cursor、Copilot 等检测到的 agent，并支持各平台的插件安装方式
- 本地嵌入 FalkorDB 运行，无需账号、API key、遥测；auryn quickstart 可直接启动图查看器

## 适用场景

- 改动共享函数前让 agent 列出直接与间接调用方
- 评估分支 diff 的影响范围后再合并 PR
- 在不熟悉的代码库中追踪请求从端点到数据库的路径
- 跨多个相互调用的服务仓库做结构化查询

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: Auryn builds a graph of your code, on your machine.
> L72: It then registers the `auryn` MCP server with every agent it detects (Claude Code, Codex, GitHub Copilot and Cursor
> L78: On Claude Code you can install the plugin instead, with no `pip install` step. It needs uv and an installed Python 

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/Auryn 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 398 --> 494
    line [406, 445, 453, 455, 463, 468, 470, 474, 475, 477, 478, 480, 482, 483, 484, 485, 486, 486]
```

2026-12-02 406 → 2026-12-31 486（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `3e34b4a0154e` · [字段定义](../../DATASET.md)*
