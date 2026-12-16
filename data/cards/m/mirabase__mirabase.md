# mirabase/mirabase

⭐ 311 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/mirabase/mirabase) · [官网](https://mirabase.io) · 组织维护

**AI agent 的文件系统+知识库+长期记忆引擎**

Mirabase 提供一个自托管或托管的引擎：agent 通过 REST 或 MCP 读写带版本的文件，每次改动被解析并索引以支持语义搜索，并从中提取带出处的记忆（每条记忆引用其来源文件版本与句子）。其 context compiler 按任务在 token 预算内返回所需段落与记忆。README 提供 LoCoMo 基准数据：与整段对话放入 prompt 相比输入 token 减少 82%，准确率保持在 96%。本地 starter 以 Docker 运行，记忆与回答需自接模型（provider key 或 Ollama）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 版本化文件系统：REST/MCP 写入，改动可 diff 与回滚
- 记忆带出处：引用文件版本与来源句子，随文件变化跟随
- context compiler 在 token 预算内返回任务所需段落与记忆
- MCP 端点支持按 agent 发放作用域受限的 API key

## 适用场景

- 让编码 agent（Claude Code/Codex）跨会话保存和检索项目记忆
- 为多 agent 团队搭建共享的文件与知识库
- 按 token 预算为 agent 任务组装带出处的上下文

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Mirabase is the open-source agentic Dropbox: one engine that gives AI agents a file system, a knowledge base and 
> L26: - **Versioned files.** Agents write files and conversations over REST or MCP; every change is a version you can dif
> L146: To do it by hand: the engine serves an MCP endpoint at `$MIRABASE_API_URL/mcp`. Never put the root key in a long-l

## 星数曲线

```mermaid
xychart-beta
    title "mirabase/mirabase 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 62 --> 259
    line [78, 91, 113, 149, 189, 243]
```

2026-12-10 78 → 2026-12-16 243（+165）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `734c6ba1d69d` · [字段定义](../../DATASET.md)*
