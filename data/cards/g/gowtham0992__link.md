# gowtham0992/link

⭐ 243 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/gowtham0992/link) · [官网](https://gowtham0992.github.io/link/) · 个人维护

**为多个本地 AI agent 提供统一本地记忆层**

Link 是面向本地 AI agent 的开源记忆层：将笔记、转录、截图等原始素材整理为可查阅的 Markdown wiki，显式记忆需用户审批后才持久化。通过 CLI、MCP、官方 skills 或本地查看器向 agent 返回带来源的紧凑上下文。记忆层本身不使用 LLM，保存、去重、矛盾检查与召回均为确定性流程；支持记忆携带规则并在工具调用前检查，提供回执查看每个会话收到的记忆。支持 Claude Code、Cursor、Codex 等多 agent 共享同一份记忆。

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

- 多 agent（Claude Code/Cursor/Codex 等 11 种）共享一份本地 Markdown 记忆
- 审批门控写入：agent 只能提议，用户批准后才持久化
- 记忆层无 LLM 参与写路径，保存/去重/召回为确定性流程
- 记忆可携带规则，在 agent 工具调用前进行检查

## 适用场景

- 让多个编码 agent 之间共享偏好与项目决策记忆
- 防止 agent 在会话中执行已否决的操作（如 git push --force）
- 将私有笔记整理为 agent 可检索的本地 wiki

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L91: Link is an open-source memory layer for local AI agents. Raw sources become an
> L93: memories. Agents retrieve compact, source-backed context through the CLI, MCP,
> L109: 1. **Capture** notes, transcripts, docs, screenshots, and project context in `raw/`.

## 星数曲线

```mermaid
xychart-beta
    title "gowtham0992/link 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 219 --> 245
    line [221, 223, 227, 228, 229, 231, 232, 233, 234, 236, 238, 241, 242, 243, 243]
```

2026-11-27 221 → 2026-12-26 243（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `16da32a4339e` · [字段定义](../../DATASET.md)*
