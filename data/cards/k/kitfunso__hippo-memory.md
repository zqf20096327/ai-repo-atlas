# kitfunso/hippo-memory

⭐ 796 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/kitfunso/hippo-memory) · [官网](https://hippo-memory.com) · 个人维护

**为编程 agent 提供跨工具共享的本地记忆存储**

Hippo 把用户在某个编程 agent 会话中纠正的规则与错误写入仓库内 `.hippo/` 存储（SQLite 加 markdown 镜像），其他 agent 从同一存储读取，避免换 agent 后重新教学。默认存储零 LLM 调用，召回用 BM25 关键词加本地 Transformers.js 嵌入（约 480 MB，可用 `--no-embeddings` 跳过）；支持钉住规则、bad outcome 削弱记忆、supersede 替换、年度衰减。安装方式为 `npm install -g hippo-memory` 加 `hippo init`，Node.js 22.16+，零运行时依赖。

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

- 一条记忆被多个 agent 共享：Claude Code、Codex、Cursor、MCP 客户端等读取同一存储
- 默认路径零模型调用存储记忆，召回支持 `--why` 展示匹配依据
- markdown 镜像可 grep、commit 与 PR 评审
- 支持团队服务器共享存储（API key、角色、审计日志）

## 适用场景

- 在使用多个编程 agent 的机器上共享同一套编码规则记忆
- 把团队 agent 教训提交到仓库供 PR 评审
- 减少重复犯相同错误（内置与公开基准测试）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Inspired by the human hippocampus, hippo saves what you teach one coding agent in your repo, and your other agents r
> L17: Works with:    Claude Code, Codex, Cursor, Pi, OpenClaw, OpenCode, Hermes Agent, Junie,
> L162: |Any MCP client|`hippo mcp`, 13 tools|

## 星数曲线

```mermaid
xychart-beta
    title "kitfunso/hippo-memory 星数(近 16 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 783 --> 797
    line [785, 786, 787, 788, 790, 784, 790, 792, 793, 794, 795, 794, 793, 795, 796, 796]
```

2026-10-27 785 → 2026-11-29 796（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6f220c11c444` · [字段定义](../../DATASET.md)*
