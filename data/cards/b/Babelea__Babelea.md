# Babelea/Babelea

⭐ 11 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Babelea/Babelea) · [官网](https://crates.io/crates/babelea) · 个人维护

**面向 LLM agent 的确定性检索知识层（RAG）**

Babelea 是以 Rust 编写的知识检索系统，自称面向 LLM agent 的下一代 RAG：写入时原子化、确定性检索、固定预算打包，不使用嵌入模型；数据存储于本地 SSD/HDD，兼容本地 LLM。提供 CLI、MCP server、Rust 库三种形态，附带 Hermes Agent 与 Claude Code 的集成配置。要求 Rust 1.85+，从源码构建。README 列出 LoCoMo 与 LongMemEval-S 基准数字及 v0.2.0 版本状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无嵌入模型，写入时原子化 + 确定性检索 + 固定预算打包
- CLI / MCP server / Rust 库三种使用形态
- 数据存本地 SSD/HDD，面向本地 LLM 与安全环境
- 附 Hermes Agent 与 Claude Code 集成（含 hooks）

## 适用场景

- 为 coding agent 提供项目知识检索（如查询代码库中模块职责）
- 通过 MCP 让任意 MCP 客户端读取本地知识包
- 在离线/安全环境中为本地 LLM 构建知识层

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L5:  Next-generation RAG for LLM agents
> L24: - Native integration with harnesses: CLI, MCP, Rust library, Hermes Agent, Claude Code, Codex, T3 code, and more
> L31: cargo install babelea   # CLI / MCP server

## 星数曲线

```mermaid
xychart-beta
    title "Babelea/Babelea 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-28", "2026-12-30"]
    y-axis "stars" 5 --> 12
    line [6, 8, 9, 10, 11, 11]
```

2026-12-17 6 → 2026-12-30 11（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a67330d904b3` · [字段定义](../../DATASET.md)*
