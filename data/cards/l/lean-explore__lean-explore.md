# lean-explore/lean-explore

⭐ 88 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/lean-explore/lean-explore) · [官网](https://www.leanexplore.com/) · 个人维护

**为开发者与 AI 编码代理检索 Lean 4 声明的搜索引擎**

面向 Lean 4 生态的声明搜索引擎，已索引 Mathlib、Batteries、FLT、Lean 等项目。提供 PyPI 包：基础版连接远程 API，无需重型 ML 依赖；本地后端可选安装额外依赖，用端侧嵌入与重排模型，检索链路为 BM25 + FAISS + 重排，支持 fusion/reranker/tree 等排序方式。仓库附带 Claude Code 与 Codex 的 MCP 插件，也可接入 Cursor 等任意 MCP 客户端；MCP 工具均为只读，托管端点有每 IP 60 秒 30 次 POST 的限流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 索引 Mathlib、Batteries、FLT 等 9 个 Lean 4 项目
- 本地后端支持 BM25 + FAISS + 重排的混合检索与多种排序方式
- 提供 Claude Code 与 Codex 插件及 MCP server，工具均为只读
- 远程 API 与本地部署两种后端可选

## 适用场景

- 在写 Lean 4 证明时搜索需要用到的定理与声明
- 把声明检索接入 Claude Code/Cursor 等编码代理
- 在本地离线运行声明检索索引
- 从 Lean 源码重建数据集（贡献者）

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L50: lean-explore mcp serve --backend local
> L55: The repository includes a plugin for both Claude Code and Codex. It connects to
> L94: |MCP Server|Wire LeanExplore into Claude, Cursor, or any MCP client.|

## 星数曲线

```mermaid
xychart-beta
    title "lean-explore/lean-explore 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 82 --> 89
    line [83, 84, 85, 86, 87, 88]
```

2026-11-25 83 → 2026-12-24 88（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `56ee1f2b7908` · [字段定义](../../DATASET.md)*
