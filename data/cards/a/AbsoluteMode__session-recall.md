# AbsoluteMode/session-recall

⭐ 13 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/AbsoluteMode/session-recall) · 个人维护 · 中文 README

**为 Claude Code/Codex/Cursor 等 agent 提供共享本地语义记忆的 MCP 工具**

将 Claude Code、Codex、Cursor、Antigravity 四类编码 agent 的会话历史合并为一个本地索引，通过六个 MCP 工具（语义检索、深度导航、精确 grep、最近会话等）供新会话回溯历史决策，并保留指向原始对话轮次的出处链接。默认使用内置 CPU 嵌入模型与本地 SQLite，无需 API key；可选配置 Voyage 等托管嵌入或 OpenAI 兼容本地模型驱动 explore。以 Python CLI（含 MCP server）加各宿主插件形式分发，通过 pipx 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个 agent 的会话历史合并为同一本地索引，跨工具共享记忆
- 六个 MCP 工具：recall_search/explore/expand_around/step/grep/recent_sessions
- 默认内置 ONNX 嵌入模型与本地 SQLite，无需 key 即可运行
- 检索命中带出处与时间戳，工具输出与推理原文可按需展开

## 适用场景

- 新会话快速找回数周前其他 agent 讨论过的决策与结论
- 修 bug 前先查历史：是否见过、当时怎么修的
- 在多个 agent 订阅/工具间切换而不丢失项目上下文
- 按仓库/日期过滤，只召回当前项目的相关会话

## 场景标签

`Agent 记忆` `语义搜索` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L18: Session Recall turns that history into one local-first index and serves it back through
> L130: Two pieces: a Python CLI (which also ships the MCP server) and a plugin that wires it into
> L76: Every discovery tool accepts an optional `source` (`claude` | `codex` | `cursor` | `antigravity`),

## 星数曲线

```mermaid
xychart-beta
    title "AbsoluteMode/session-recall 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a0016032e5fe` · [字段定义](../../DATASET.md)*
