# kitfunso/hippo-memory

⭐ 809 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kitfunso/hippo-memory) · [官网](https://hippo-memory.com) · 个人维护

**给编码 agent 的本地共享记忆库：一次教训，各 agent 通用**

面向使用多个编码 agent 的开发者的记忆存储工具：通过 hook 捕获会话中纠正过的错误并写成规则，存入仓库内 .hippo/ 存储（SQLite + markdown 镜像），各 agent 会话开始时加载同一存储。默认存取路径零模型调用，关键词检索无需网络；可选本地 Transformers.js 嵌入器按语义召回，`hippo sleep` 在配置 API key 时才调用 Anthropic 或自建 OpenAI 兼容端点。MIT 开源，Node.js 22.16+ 运行，另提供团队服务器商业版试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次写入、多 agent 共读的本地 .hippo/ 存储（SQLite + markdown 镜像可提交评审）
- 默认存取零模型调用、关键词检索无网络依赖
- 支持 Claude Code/Codex/Cursor/Gemini CLI 等及任意 MCP 客户端（13 个 MCP 工具）
- 预注册基准测试：修正后的错误重复率较内置记忆降低

## 适用场景

- 在 Claude Code 与 Cursor 等多个 agent 之间保持相同的经验教训与规则
- 把 agent 学到的规则作为 markdown 提交到仓库，团队在 PR 中评审
- 用本地 dashboard 审查、固定或遗忘各项目的记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **One memory for every agent you'll ever use.**
> L5: Inspired by the human hippocampus, hippo saves what you teach one coding agent in your repo, and your other agents r
> L25: Works with:    Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, Pi, OpenClaw, OpenCode,

## 星数曲线

```mermaid
xychart-beta
    title "kitfunso/hippo-memory 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-24"]
    y-axis "stars" 792 --> 810
    line [793, 795, 796, 799, 801, 802, 803, 805, 807, 808, 809, 809]
```

2026-11-25 793 → 2026-12-24 809（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `21c7a6a9c0b2` · [字段定义](../../DATASET.md)*
