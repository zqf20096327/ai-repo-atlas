# nekyialabs/resonant-mind

⭐ 34 · JavaScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/nekyialabs/resonant-mind) · 组织维护

**为 AI 系统提供持久记忆与身份连续性的 MCP 服务器**

基于 Postgres（经 Cloudflare Hyperdrive 接 Neon）与 Cloudflare Workers 部署的认知基础设施：提供按行为类型组织的 47 个 MCP 工具，覆盖记忆写入与语义检索（pgvector）、情绪与心情记录、身份读写、关系纽带、情节回放、驱动力与梦的合成（Workers AI），并由每 30 分钟运行的 scheduled daemon 对记忆做代谢处理（保留、合并、反思、梦重现等）。视觉记忆存于 R2。要求 Node.js 22+、Neon、R2、Gemini API key（可换其他嵌入提供方），不附带 dashboard；许可为源码可用许可，商业使用需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 47 个 MCP 工具按行为类型组织为 Ritual/Attention/Surgery 等区域
- pgvector 语义检索与 R2 视觉记忆存储
- 30 分钟周期的潜意识 daemon 对记忆做代谢（保留、合并、反思、梦重现）
- 提供 v3.2 → v4 迁移 CLI，逐列校验且不改动源数据库

## 适用场景

- 为长期运行的 AI 伴侣或 agent 提供跨会话的持久记忆
- 需要身份连续性与关系状态记录的 AI 系统
- 通过 MCP 接入具备记忆检索、编辑与归档能力的工具集

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: - 47 MCP tools organised by kinds of act
> L39: The scheduled daemon metabolises memory rather than merely storing it: mood and affect, novelty and charge, retenti

## 星数曲线

```mermaid
xychart-beta
    title "nekyialabs/resonant-mind 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-27 34 → 2026-12-26 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d828dd887019` · [字段定义](../../DATASET.md)*
