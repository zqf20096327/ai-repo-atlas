# Goldziher/basemind

⭐ 127 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Goldziher/basemind) · [官网](https://basemind.ai) · 个人维护

**为编码 agent 提供代码/文档/记忆上下文的 MCP 服务器与 CLI**

以本地索引为核心的上下文层：扫描代码（tree-sitter，300+ 语言）、git 历史、文档（PDF/Office/HTML 等，含 OCR 与命名实体识别）和 agent 记忆，通过 MCP 服务器与对应 CLI 命令提供符号大纲、引用查找、文档检索、记忆存取与多 agent 消息协调。同一用户后台 daemon 持有索引并增量更新。安装方式覆盖多个编码 agent 的插件市场、Homebrew/npm/pip/cargo 与 GitHub 二进制。Cargo 源码构建需 Rust 1.100.0+，部分平台仅能从源码构建。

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

- tree-sitter 映射 300+ 语言的代码大纲、符号引用与调用点，结果带文件路径与行号
- 9 种编码 agent 的插件安装通道，另可注册为任意 MCP 客户端的服务器
- 按语义检索 PDF/Office/HTML/邮件/notebook 等文档并给出引用
- agent 间共享线程与收件箱的消息协调机制

## 适用场景

- 让编码 agent 读取文件大纲与调用点，减少整文件读取的 token 消耗
- 在 agent 会话中查询符号定义、git blame 与语义文档检索
- 同一机器上多个 agent 通过共享线程协作

## 场景标签

`Agent 记忆` `语义搜索` `OCR` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The context and communication layer for coding agents.**
> L59: |**Code**|What a file contains, where a name is defined, one symbol's body, text and meaning search, and the call s
> L205: `basemind scan` reads a project once, in parallel. It maps the code with [tree-sitter] across

## 星数曲线

```mermaid
xychart-beta
    title "Goldziher/basemind 星数(近 7 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-13", "2026-12-22"]
    y-axis "stars" 119 --> 128
    line [120, 123, 124, 125, 126, 127, 127]
```

2026-11-15 120 → 2026-12-22 127（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `62b73028357b` · [字段定义](../../DATASET.md)*
