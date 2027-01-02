# Pseudogiant-xr/Pseudolife-MCP

⭐ 10 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Pseudogiant-xr/Pseudolife-MCP) · 个人维护 · 中文 README

**为编码 Agent 提供本机共享长期记忆的 MCP 服务器**

在本地以 Docker 运行的 MCP 服务器，让 Claude Code、Codex 等 MCP 客户端读写同一份长期记忆：一个 Agent 存入的事实可被其他 Agent 在新会话、上下文压缩或重启后检索到。后台有「做梦」机制把零散笔记整理成当前事实与知识图谱，另提供事实修正替换、语义+精确词混合检索、外部资料库、备份恢复、多机共享和网页控制台。安装器负责连接各 Agent 并选择提取模型模式；数据默认存本机 PostgreSQL，是否发送给模型提供方由用户决定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多个编码 Agent（Claude Code、Codex 等）共享同一份本机记忆
- 「做梦」后台整理：笔记转为当前事实与知识图谱
- 语义与精确词统一排序检索；支持修正替换与历史版本留存
- 网页控制台展示事实、历史、知识图谱与待审内容

## 适用场景

- 在新会话中免于向每个 Agent 重复解释项目环境
- 让 Claude Code 存入的部署信息被 Codex 查到
- 把项目文档（文本/Markdown/HTML/PDF）与 Agent 记忆放在一起检索
- 通过控制台核查 Agent 实际存了什么

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L13: **One long-term memory that all your coding agents share, on your own computer.**
> L15: Pseudolife-MCP gives Claude Code, Codex and other MCP clients a single
> L18: It runs in Docker on your own machine, and it is for people who work with

## 星数曲线

```mermaid
xychart-beta
    title "Pseudogiant-xr/Pseudolife-MCP 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a1095c9c2418` · [字段定义](../../DATASET.md)*
