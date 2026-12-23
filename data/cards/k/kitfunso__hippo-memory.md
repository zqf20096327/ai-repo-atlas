# kitfunso/hippo-memory

⭐ 809 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kitfunso/hippo-memory) · [官网](https://hippo-memory.com) · 个人维护

**为编码 agent 提供跨工具共享的本地记忆存储**

Hippo 把你教会某个编码 agent 的规则与教训写入项目内的 SQLite 存储（附 markdown 镜像可提交审阅），其他 agent 从同一存储读取，切换工具不丢失经验。捕获经 SessionEnd hook，检索用关键词匹配且默认零模型调用，附带弱化错误记忆、每日 git 学习、本地 dashboard、MCP server（13 工具）。支持 Claude Code、Codex、Cursor、Gemini CLI 等 15+ agent 及任意 MCP 客户端；本地嵌入器约 480 MB，可选跳过。团队版为商业形态（7 天试用）。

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

- 多 agent 共享一个记忆存储：Claude Code/Codex/Cursor/Gemini CLI 等 15+ 工具与任意 MCP 客户端
- 默认路径存储零 LLM 调用，关键词检索无模型无网络
- SQLite + markdown 镜像，可 grep、commit、PR 审阅
- 记忆弱化/固化机制：坏结果减权、pinned 不衰减

## 适用场景

- 切换不同编码 agent 时保留同一份项目记忆
- 让团队通过 git 审阅和共享 agent 规则
- 在只能内网/自控机器的环境本地保存 agent 教训

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Inspired by the human hippocampus, hippo saves what you teach one coding agent in your repo, and your other agents r
> L60: `hippo init` creates a `.hippo/` store in the project, adds a short block to an existing `CLAUDE.md` or `AGENTS.md`
> L152: |Agent|What hippo adds|

## 星数曲线

```mermaid
xychart-beta
    title "kitfunso/hippo-memory 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-23"]
    y-axis "stars" 792 --> 810
    line [794, 793, 795, 796, 799, 801, 802, 803, 805, 807, 808, 809, 809]
```

2026-11-24 794 → 2026-12-23 809（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `933341e3d09b` · [字段定义](../../DATASET.md)*
