# Goldziher/basemind

⭐ 125 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Goldziher/basemind) · [官网](https://basemind.ai) · 个人维护

**为编码 agent 提供统一上下文与通信层的 MCP 服务器**

以单个 MCP 服务器形式为编码 agent 提供上下文能力：基于 tree-sitter 的代码结构索引（300+ 语言）、文档语义搜索、跨 agent 共享记忆与线程消息、git 历史/blame/diff 查询。每个工具附带同名 CLI 命令，结果返回文件路径与行号以减少 token 读取。支持 10+ agent harness 的插件安装，也可作为通用 MCP 服务器或独立 CLI 运行。源码构建需 Rust 1.100.0+，预编译二进制覆盖 macOS/Linux/Windows 主流平台。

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

- tree-sitter 代码映射覆盖 300+ 语言，4 种主流语言支持定义解析
- 文档搜索支持 PDF/Office/HTML/邮件/notebook 等，含 OCR 与 NER
- 同一机器上的 agent 可通过线程与收件箱相互通信
- 提供 brew/npm/pip/cargo/GitHub releases 多渠道安装

## 适用场景

- 让编码 agent 按符号与调用点读取代码而非整文件
- 多个 agent 在同一仓库的不同 worktree 间共享记忆与消息
- 对仓库内文档做带引用的语义搜索

## 场景标签

`语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The context and communication layer for coding agents.**
> L104: ### As an MCP server
> L57: |Capability|What it answers|MCP tools|

## 星数曲线

```mermaid
xychart-beta
    title "Goldziher/basemind 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-16", "2026-11-20", "2026-11-26", "2026-11-30"]
    y-axis "stars" 111 --> 126
    line [113, 114, 115, 112, 117, 119, 120, 123, 124, 125, 125]
```

2026-10-28 113 → 2026-11-30 125（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0549572a5291` · [字段定义](../../DATASET.md)*
