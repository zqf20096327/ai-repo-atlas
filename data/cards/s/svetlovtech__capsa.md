# svetlovtech/capsa

⭐ 49 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/svetlovtech/capsa) · [官网](https://svetlovtech.github.io/capsa/) · 个人维护

**AI agent 的自托管记忆与知识库：Markdown 知识经 MCP 供 agent 检索**

以 Go 编写、基于自托管 HelixDB 的 agent 记忆/知识库：存储 OKF（Open Knowledge Format）Markdown 包——带 YAML frontmatter 与链接的类型化概念，通过 MCP（Streamable HTTP 或 stdio）提供按词（BM25 类）与按义（embeddings）检索、整篇读取、带版本检查的写入、原始笔记入队与整理为概念。capsa 本身不调用任何生成模型，整理判断由 agent 完成；笔记为明文，无加密设置，支持 1:1 导出。单二进制 + 单服务器，Docker Compose 一键运行，提供 linux/macOS/Windows 安装包、Scoop/Homebrew 及 MCP Registry 条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OKF Markdown 为存储格式，capsa export 可 1:1 导出，无锁定
- 按词与按义双路检索，检索路径无生成模型，仅一次 embeddings 调用加排序
- 每次写入带 expected_version 版本检查与审计行，human-reviewed 锁与 47 条规则的 linter
- 支持本地 embeddings 端点，文本可不出主机

## 适用场景

- 让编码/研究 agent 跨会话保存并找回项目决策与结论
- 多个 coding agent（如 Claude Code、OpenCode）共享一份 runbook 与任务队列
- 敏感语料（俄语/英语）全本地检索，文本不发给厂商
- 构建由 agent 编辑、人工确认的 wiki 式记忆库

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L45: **capsa** is a memory and knowledge base for AI agents over a HelixDB server you run yourself. It stores OKF (Open 
> L55: Two consequences. **OKF is the format:** a knowledge base is a directory of typed markdown — readable by agents, di
> L64: - **A team of coding agents** — OpenCode, Claude Code — over a base of markdown that exists already: runbooks, deci

## 星数曲线

```mermaid
xychart-beta
    title "svetlovtech/capsa 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 43 --> 50
    line [44, 45, 46, 45, 46, 47, 49, 49]
```

2026-12-04 44 → 2026-12-17 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8725c1a406ce` · [字段定义](../../DATASET.md)*
