# memtomem/memtomem

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/memtomem/memtomem) · [官网](https://memtomem.com/ltm/) · 组织维护 · 中文 README

**给 AI 编码代理的本地 Markdown 长期记忆库**

以本地 Markdown 文件保存项目笔记与决策，通过 MCP 供多个编码代理（Claude Code、Codex CLI、OpenCode、Cursor 等）共享同一记忆库，支持跨代理 handoff 检查点保存/恢复。默认用 BM25 关键词检索且不调用 LLM、不外发文本；可选启用 ONNX 本地嵌入做关键词+语义混合检索，也可配置 Ollama/OpenAI 嵌入与 Cohere 重排。提供 mm CLI、Web UI 与浏览器演示；状态为 beta，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记忆以本地 Markdown 存储，用户可直接读取、编辑与版本管理
- BM25 + 可选 ONNX 嵌入的混合检索，默认不调用 LLM
- 单一存储跨 Claude Code/Codex/OpenCode/Kimi Code/Antigravity 共享，支持 handoff 会话交接
- 提供 handoff/brief/harvest 三个按需调用的插件命令，默认 hook-free

## 适用场景

- 在新会话中让编码代理找回上一个会话保存的决策与笔记
- 在 Claude Code 与 Codex CLI 之间做会话交接
- 跨多个编码工具共享同一份项目记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: > memtomem saves project notes and decisions as local Markdown files. Your coding agent can find them in a new sessi
> L84: - **Share a store across tools.** Claude Code, Codex CLI, OpenCode, Kimi Code, and Antigravity share one local stor
> L171: In a new Claude Code session, run `/memtomem:brief`. For the equivalent command in other agents, see the Project w

## 星数曲线

```mermaid
xychart-beta
    title "memtomem/memtomem 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-21 26 → 2026-12-20 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b75cfa1d42a1` · [字段定义](../../DATASET.md)*
