# terraphim/terraphim-ai

⭐ 90 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/terraphim/terraphim-ai) · [官网](https://terraphim.ai) · 组织维护

**本地运行的隐私优先 AI 助手：跨个人/团队/公开知识源做确定性搜索**

以 Rust 实现的本地 AI 助手，核心机制是基于知识图谱与 Aho-Corasick 自动机评分的语义搜索（Rolegraph），可检索本地 Markdown、Notion、Jira、GitHub、StackOverflow 等数据源，并支持 Markdown/HTML/Wiki 链接。提供 HTTP API 服务器（默认仅回环访问，非回环需 API key）、终端 Agent（REPL+CLI）、Web/Svelte 前端与 Tauri 桌面端。轻量化声明为 15 MB 内存占用；AI 对话通过 OpenRouter 与 Ollama 接入；含基于 GitHub Releases 的自更新机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 知识图谱 + Aho-Corasick 自动机评分的语义搜索
- 本地基础设施运行，默认回环模式、非回环绑定需 API key
- 多语言分发：crates.io/npm/PyPI 三类包
- 终端 Agent 支持 OpenRouter/Ollama 对话与 Firecracker microVM 沙箱执行

## 适用场景

- 在本地统一搜索个人笔记、团队知识库与公开代码站
- 为 Claude Code/Cursor/Aider 会话历史做跨工具检索
- 以 TUI REPL 进行 AI 对话与文件语义分析
- 用 Quickwit 配置检索应用日志做事件调查

## 场景标签

`AI 助手` `语义搜索` `知识图谱` · 领域:对话与助手

## 证据(README 行号)

> L11: Terraphim is a privacy-first AI assistant that works for you under your complete control and is fully deterministic
> L336:  graph that uses a scoring function (an Aho-Corasick automata build from the

## 星数曲线

```mermaid
xychart-beta
    title "terraphim/terraphim-ai 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-22"]
    y-axis "stars" 87 --> 92
    line [88, 90, 91, 90, 90]
```

2026-11-23 88 → 2026-12-22 90（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `76cac04f3488` · [字段定义](../../DATASET.md)*
