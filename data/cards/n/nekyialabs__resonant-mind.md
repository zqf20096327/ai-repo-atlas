# nekyialabs/resonant-mind

⭐ 34 · JavaScript · NOASSERTION · 推送 2026-11-16 · [GitHub](https://github.com/nekyialabs/resonant-mind) · 组织维护

**为 AI 系统提供持久记忆与身份连续性的 MCP 服务器**

基于 Postgres（经 Cloudflare Hyperdrive 接 Neon）的认知基础设施，以 MCP 服务器形式对外提供 47 个按行为类别（Ritual/Attention/Surgery/Compass/Spine 等）组织的工具，覆盖语义检索（pgvector）、情绪记录、身份修订、关系纽带、情节回溯与驱动力；后台守护进程每 30 分钟执行记忆代谢（巩固、反思、梦境生成、孤儿检测）。部署在 Cloudflare Workers 上，需 Node.js 22+、Neon Postgres（vector 扩展）、R2 与 Gemini API key；迁移器支持从 v3.2 D1/SQLite/Postgres 迁入且不改动源库。许可为源码可用许可，商业使用需另行授权。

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

- 47 个 MCP 工具按行为类别组织，含身份、情绪、关系与驱动力
- pgvector 语义检索与 R2 视觉记忆
- 每 30 分钟的潜意识代谢守护进程（巩固/反思/梦境）
- v3.2 → v4 迁移器：不改动源库、逐列校验迁移结果

## 适用场景

- 为长期运行的 AI 伴侣/agent 提供跨会话持久记忆
- 需要身份连续性与情绪状态的 AI 人格系统
- 从 v3.2 数据库迁移旧 mind 到 v4 架构

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: - 47 MCP tools organised by kinds of act
> L43: - Node.js 22+

## 星数曲线

```mermaid
xychart-beta
    title "nekyialabs/resonant-mind 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-15", "2026-12-09"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-10 32 → 2026-12-09 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5a53f9a85942` · [字段定义](../../DATASET.md)*
