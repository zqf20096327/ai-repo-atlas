# jxoesneon/mempalace-rs

⭐ 40 · HTML · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jxoesneon/mempalace-rs) · [官网](https://crates.io/crates/mempalace-rs) · 个人维护

**为 AI agent 提供本地离线长期记忆的 Rust 系统**

用 Rust 实现的本地、离线优先记忆系统：把本地代码库与对话挖掘进结构化、可检索的"记忆宫殿"，含 L0-L3 四层记忆栈、AAAK 压缩（约 30x token 缩减）、带时间区间的时序知识图谱、SQLite 与向量存储。通过 20 个 MCP 工具供 agent 调用，提供 CLI（mine/search/prune/mcp-server 等）与 15+ 平台接入指南。安装需 Rust 1.70+ 并从源码编译；Crates.io 安装标注为尚未可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- L0-L3 四层记忆栈与 AAAK 压缩（约 30x token 缩减）
- 带 valid_from/valid_to 的时序知识图谱
- 20 个 MCP 工具供 agent 通过 stdio 调用
- 支持 Android Termux（ARM64），提供 onnxruntime 环境脚本

## 适用场景

- 让编程 agent 长期记住项目代码库的上下文
- 为 agent 对话建立可语义检索的持久记忆
- 对记忆做语义去重与知识图谱时间线查询

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L11: A high-performance, local, offline-first memory system built in Rust. Gives agents long-term retention by mining lo
> L18: - **20 MCP Tools**: Full Model Context Protocol integration for agent interaction

## 星数曲线

```mermaid
xychart-beta
    title "jxoesneon/mempalace-rs 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-12-04 39 → 2027-01-02 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8188f737f626` · [字段定义](../../DATASET.md)*
