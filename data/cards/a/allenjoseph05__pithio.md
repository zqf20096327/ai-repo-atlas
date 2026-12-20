# allenjoseph05/pithio

⭐ 23 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/allenjoseph05/pithio) · [官网](https://pithio.dev) · 个人维护

**为 AI 编码代理压缩上下文以减少 token 消耗的本地 CLI 工具**

在模型读取之前缩短 agent 从终端、API、网页和 MCP 工具读取的文本与数据；每条压缩输出标注压缩级别（Lossless/Repeats only/Focused）并说明省略内容，原文以句柄形式保留在本地，可通过 pithio more/q/grep 及 SQL 查询恢复细节。安装后用 pithio setup 一条命令接入本机所有编码 agent，本地运行不外发数据，输出确定性以保持 prompt cache 有效。提供 Python SDK 与 MCP 网关模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级压缩标注机制，每条输出声明省略了什么
- 句柄式原文恢复：分页读取、grep、SQL 查询
- pithio setup 一条命令接入全部编码 agent
- 本地运行，原文仅保留一天且可随时删除

## 适用场景

- 降低编码 agent 会话的工具输出 token 开销
- 让 agent 读取长日志和 API 响应时保留细节回查能力
- 通过 MCP 网关为任意客户端统一压缩工具结果

## 场景标签

 · 领域:开发者工具/LLM 上下文工程

## 证据(README 行号)

> L7: **Local context compression for AI agents. Less to read, details within reach.**
> L34: pithio setup            # every coding agent on this computer, for all projects

## 星数曲线

```mermaid
xychart-beta
    title "allenjoseph05/pithio 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20"]
    y-axis "stars" 4 --> 25
    line [5, 13, 16, 19, 20, 21, 22, 24, 23]
```

2026-12-06 5 → 2026-12-20 23（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1e4e8ddad3cd` · [字段定义](../../DATASET.md)*
