# Lng-ux/context-tomb-stone

⭐ 6 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Lng-ux/context-tomb-stone) · [官网](https://www.npmjs.com/package/context-tomb-stone) · 个人维护 · 中文 README

**编码 agent 的上下文无损过滤代理：大工具结果移出窗口留墓碑**

以本地代理、hook 与插件三种接入方式工作的编码 agent 上下文管理工具：将大的工具返回结果移出上下文窗口，原位置留一行携带元数据的墓碑，原文以 zstd 压缩存入本地 SQLite 台账，可经 ctm show 逐字节还原；仅处理工具结果，不改写用户消息与模型回复。提供按会话预算的分批搬移、7/30 天分级清理与会话日志回查。npm 全局安装，要求 Node 22+。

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

- 工具结果移出窗口、原地墓碑，台账逐字节无损还原
- 按会话预算分批搬移，最后 6 条工具结果与小块永不移动
- SQLite (WAL) + zstd + 内容哈希去重，FTS5 trigram 检索
- 与 billion-context 折叠共存：先墓碑后折叠，代理自动链式转发

## 适用场景

- 长任务编码 agent 会话中减少工具结果对每轮 token 的重复计费
- 与长上下文（billion-context）方案叠加使用
- 事后按关键词检索或还原历史工具输出

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: **An artificial metamemory for coding agents.** Big tool results leave the context window; a one-line tombstone car
> L20: ctm proxy            # local proxy on http://127.0.0.1:18789

## 星数曲线

```mermaid
xychart-beta
    title "Lng-ux/context-tomb-stone 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-23", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-13 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `20ec510d381b` · [字段定义](../../DATASET.md)*
