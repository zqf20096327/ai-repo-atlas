# ducks/claux

⭐ 21 · Rust · 推送 2026-12-20 · [GitHub](https://github.com/ducks/claux) · 个人维护

**Rust 终端 AI 编码助手：多供应商模型、工具执行与会话管理**

以 Rust 编写的终端 AI 编码助手，提供流式对话、工具执行（读/写/编辑/搜索/Bash 等）、交互式权限确认、SQLite 会话持久化与上下文压缩。支持多供应商模型接入，含按模型的费用统计、子代理、后台任务与另一个模型做代码评审。通过 cargo 从 crates.io 或源码安装，需 Rust 1.88+，发布二进制附 SHA-256 校验，支持 Linux/macOS/Windows x86-64 等平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式对话与工具执行（Read/Write/Edit/Grep/Bash/WebFetch/Agent）
- SQLite 会话持久化与回合检查点（/diff、/undo-turn）
- 多供应商接入：Anthropic、OpenAI、Ollama 或任意 OpenAI 兼容端点
- 按模型的 token 用量与美元成本估算、自动上下文压缩

## 适用场景

- 在终端中通过对话让模型读取和修改代码文件
- 对写入和 Bash 命令进行逐条权限确认与审计
- 用另一配置模型在后台做只读代码评审
- 长期会话管理：恢复历史、压缩上下文、跟踪花费

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A terminal-based AI coding assistant written in Rust. Streams responses, executes tools, manages sessions, and stays
> L33: - **Multi-provider** — Anthropic, OpenAI, Ollama, or any OpenAI-compatible endpoint

## 星数曲线

```mermaid
xychart-beta
    title "ducks/claux 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-23 21 → 2026-12-22 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `21ad8f254c78` · [字段定义](../../DATASET.md)*
