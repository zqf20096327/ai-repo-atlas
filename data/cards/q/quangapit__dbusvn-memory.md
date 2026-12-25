# quangapit/dbusvn-memory

⭐ 3 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/quangapit/dbusvn-memory) · 个人维护

**给编程 Agent 提供跨会话长期记忆的插件与协议**

DBUSVN Memory 让编程 Agent 把决策、规则、偏好、已完成任务与已解决 bug 记录为磁盘上的 Markdown 文件，Agent 开工前读取、结束后追加，避免同一问题重复调试。数据全部留在本地，不监听端口。支持 OpenCode、Claude Code、Codex 等二十余种主机：多数装原生插件，其余读取随仓库分发的规则文件。提供 /memory、/search、/learn、/train 等命令，可选 SQLite 索引支持 BM25 检索与知识图谱，嵌入默认关闭。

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

- 以 Markdown 文件为事实来源，本地存储，无需端口与网络
- 覆盖 20+ 编程 Agent 主机：原生插件或规则文件两种接入方式
- 学习模式 /train 自动筛选持久知识并过滤密钥与闲聊
- 混合检索：字段匹配+BM25+重要性反馈+可选嵌入重排

## 适用场景

- 让 Agent 记住项目决策与个人偏好，跨会话积累经验
- 维护已解决 bug 的 playbook，避免重复排查
- 在上下文接近上限时自动压缩以继续工作

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: DBUSVN gives a coding agent a memory that outlives the session. Decisions, rules,
> L21: It works with OpenCode, Claude Code, Codex, GitHub Copilot CLI, Gemini CLI, Pi,

## 星数曲线

```mermaid
xychart-beta
    title "quangapit/dbusvn-memory 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bbf46d701af5` · [字段定义](../../DATASET.md)*
