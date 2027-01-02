# GiulioDER/RE-call

⭐ 12 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/GiulioDER/RE-call) · [官网](https://re-call.dev/) · 个人维护

**给 Claude Code/Codex 等 AI 编码代理提供本地持久记忆的 MCP 服务器**

RE-call 是面向 AI 编码代理的开源持久化记忆 MCP 服务器，支持 Claude Code、Codex、OpenCode、Hermes 共享同一存储，后端可选本地 SQLite（Lite）或自托管 PostgreSQL + pgvector。检索采用稠密向量与全文检索的混合排序（RRF 融合），每条结果带 verdict、校准置信度与可引用证据，无结果达标时弃答而非返回最近似条目；支持 supersedes 置换排序、有效期标记与遗忘擦除。pip 安装，无需 Docker 与 API key。AGPL-3.0，闭源集成需商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索（向量+全文）经 RRF 融合，带校准置信度与 verdict
- 无结果达标时弃答（abstain），不返回最近似条目
- supersedes 排序、有效期（valid_from/valid_until）与 forget 字节擦除
- 多代理共享同一存储：Lite 用 SQLite，团队用 PostgreSQL + pgvector

## 适用场景

- 让 Claude Code 跨会话记住决策与修正
- 多个编码代理读写同一份项目记忆
- 为团队自托管带访问令牌的代理记忆服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: RE-call is open-source persistent memory for AI coding agents: an MCP memory server that
> L139: RE-call is hybrid retrieval with rank fusion: on SQLite or PostgreSQL, it combines dense vectors
> L145: **The trust layer** abstains when no result clears a threshold calibrated on your own store.

## 星数曲线

```mermaid
xychart-beta
    title "GiulioDER/RE-call 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-07 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6427c98590a7` · [字段定义](../../DATASET.md)*
