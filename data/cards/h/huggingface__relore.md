# huggingface/relore

⭐ 76 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/huggingface/relore) · 组织维护

**为 coding agent 索引仓库 issue/PR 历史并核对当前代码**

relore 将一个仓库完整的 issue 与 pull-request 历史建索引，并在服务端维护一份工作克隆，通过单一 HTTP API 提供。面向 agent 与做分诊的人，回答三类问题：是否已有人在处理（inflight/brief）、为什么代码如此（thread/why/search，带作者与信任层级）、结论是否仍成立（grep/symbol/copies 对照 HEAD）。每次查询为 Postgres 查询，不发起 GitHub 请求。限制：索引存在新鲜度滞后，之后的 GitHub 变更不可知；运行需 Postgres 与只读 GitHub token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 评论级检索结果附带作者、信任层级、时间与 URL
- 信任层级（maintainer/contributor/bot）作为过滤器，默认排除机器作者
- 服务端保留工作克隆，why/grep/symbol/copies 直接对照 HEAD
- 每查询一次 Postgres 查询、零 GitHub 请求，支持多 agent 并行

## 适用场景

- 让 agent 先查是否已有在审的修复，避免重复打补丁
- 查询某函数历史上被说过什么、哪些方案被否决
- 核对三年前的 review 结论在当前代码里是否仍成立
- 分诊新 issue 时一页查看相关线程与人物背景

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: `relore` indexes a repository's complete issue and pull-request history and keeps a working
> L27: Relore connects project history with current code to answer an agent's three questions.
> L71: - `docs/agents.md` — wiring it into a harness (not to be confused with

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/relore 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 7 --> 82
    line [13, 39, 61, 69, 71, 72, 74, 75, 76, 76]
```

2026-12-03 13 → 2027-01-02 76（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `8dca7883c731` · [字段定义](../../DATASET.md)*
