# kitfunso/hippo-memory

⭐ 812 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/kitfunso/hippo-memory) · [官网](https://hippo-memory.com) · 个人维护

**为多个编码 agent 提供共享的本地记忆存储库**

在项目仓库内维护一个记忆存储（SQLite 加 markdown 镜像），把你在某个编码 agent 中纠正过的规则保存下来，其他 agent 在新会话中读取同一存储，规则在首条提示前加载。默认路径零 LLM 调用保存记忆；通过 hooks、插件或 MCP server 接入约 15 种编码工具；提供召回、弱化、取代、合并（sleep）、仪表盘等 CLI 命令。需 Node.js 22.16+，本地嵌入器约 480 MB，可选 API 嵌入器。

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

- 多 agent 共读一个仓库内存储（SQLite + markdown 镜像可提交评审）
- 默认路径零模型调用保存记忆；可选本地 Transformers.js 嵌入器按语义召回
- MCP server 暴露 13 个记忆工具，支持任意 MCP 客户端
- 自带 bench 数据对比内置记忆与手写规则的重复错误率

## 适用场景

- 在 Claude Code、Codex、Cursor 等工具间切换时保留已纠正的经验
- 团队将 markdown 记忆提交到 pull request 共同评审规则
- 用 `hippo outcome --bad` 弱化错误记忆、`supersede` 更新过时事实

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L27: Works with:    Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, Pi, OpenClaw, OpenCode,
> L64: ### MCP server for Claude Code, Codex and Cursor
> L105: |**Capture**|Rules and errors from each session, found by word patterns.|`SessionEnd` hook|

## 星数曲线

```mermaid
xychart-beta
    title "kitfunso/hippo-memory 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 795 --> 813
    line [796, 799, 801, 802, 803, 805, 807, 808, 809, 810, 811, 812]
```

2026-12-02 796 → 2026-12-31 812（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ca1a76061732` · [字段定义](../../DATASET.md)*
