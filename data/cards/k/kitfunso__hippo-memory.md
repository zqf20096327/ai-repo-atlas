# kitfunso/hippo-memory

⭐ 807 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/kitfunso/hippo-memory) · [官网](https://hippo-memory.com) · 个人维护

**为编程 agent 提供跨工具共享记忆的本地存储**

以 npm 包形式提供的 agent 记忆工具：把你在某个编程 agent 中纠正过的规则与教训写入仓库内的 .hippo/ 存储（SQLite 加可提交的 markdown 镜像），其他 agent 通过 hooks、插件或 MCP server 读取同一存储。默认路径存取记忆无需模型调用，召回用 BM25 关键词加本地 Transformers.js 嵌入混合检索；hippo sleep 在设置 ANTHROPIC_API_KEY 或 OpenAI 兼容端点时可选调用模型。支持按新旧、使用频率、bad outcome 调整记忆权重。团队版为付费托管功能。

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

- 一次纠正写入，所有兼容 agent 共读同一记忆存储
- 默认存储零模型调用，召回为无网络的关键词搜索
- 本地嵌入器（Transformers.js）可选，API 嵌入器 opt-in
- 提供 MCP server（13 个工具）适配任意 MCP 客户端

## 适用场景

- 在 Claude Code、Codex、Cursor 等多个编程 agent 间共享项目经验教训
- 团队把 agent 规则以 markdown 形式提交评审
- 让 agent 记忆随仓库版本化、可 grep 可删除

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: Works with:    Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, Pi, OpenClaw, OpenCode,
> L162: |Any MCP client|`hippo mcp`, 13 tools|
> L177: - **Today:** a team server that shares one store over MCP, with API keys, roles, an audit log, and Slack and GitHu

## 星数曲线

```mermaid
xychart-beta
    title "kitfunso/hippo-memory 星数(近 15 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 791 --> 808
    line [792, 793, 794, 795, 794, 793, 795, 796, 799, 801, 802, 803, 805, 807, 807]
```

2026-11-12 792 → 2026-12-11 807（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `1946670eba50` · [字段定义](../../DATASET.md)*
