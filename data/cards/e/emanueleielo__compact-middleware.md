# emanueleielo/compact-middleware

⭐ 48 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/emanueleielo/compact-middleware) · [官网](https://pypi.org/project/compact-middleware/) · 个人维护

**给 Long-running AI agent 加上下文压缩的 DeepAgents 中间件**

将 Claude Code 的 compaction 流水线移植为可组合的 DeepAgents/LangChain 中间件：每轮先跑三级免费压缩（消息折叠、参数截断、按时间清理工具结果），超阈值才触发 9 段结构化 LLM 摘要；压缩后自动恢复最近文件与活动计划，内置 3 次失败后的熔断器，token 计数用真实 API usage 加启发式尾部估算。通过 pip 安装，状态存于进程内存、按 thread_id 键控，不跨进程共享。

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

- 三级免费压缩先行，LLM 摘要仅在超全局 token 阈值时触发
- 9 段结构化摘要 prompt 保留文件路径、代码、用户消息等细节
- 混合 token 计数：读取真实 API usage，仅对后续消息用启发式
- 压缩后自动恢复最近 5 个文件与 DeepAgents todo 计划

## 适用场景

- 长会话 agent 在不丢失关键细节的情况下管理上下文窗口
- 替换 DeepAgents 内置 SummarizationMiddleware 获得多级压缩
- 降低频繁 LLM 摘要调用带来的开销

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: **compact-middleware** takes the battle-tested compaction pipeline from Claude Code and makes it a composable DeepA
> L216: Works with Anthropic, OpenAI, and any LangChain-compatible provider.

## 星数曲线

```mermaid
xychart-beta
    title "emanueleielo/compact-middleware 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-19"]
    y-axis "stars" 46 --> 49
    line [47, 48, 48]
```

2026-11-20 47 → 2026-12-19 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `982cc875e7a0` · [字段定义](../../DATASET.md)*
