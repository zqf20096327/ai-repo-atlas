# jeranaias/attnroute

⭐ 29 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/jeranaias/attnroute) · 个人维护

**为 Claude Code 提供上下文路由与成本测量的本地钩子套件**

attnroute 是面向 Claude Code 的本地零外发钩子套件，通过注意力追踪、热衰减、共激活学习与 PageRank 依赖图对文件做分级注入（HOT/WARM/COLD），压缩上下文体积；附带 4 个行为插件（VerifyFirst 读后写检查、LoopBreaker 循环检测、BurnRate 令牌预算、ContextGuard 压缩恢复），并提供 session_state 压缩回执、read_ledger 去重、output_cap 输出截断及基于真实转录的账单对比测量。Python 3.10+，核心零依赖，MIT 许可。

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

- 4 个自动运行的行为插件：VerifyFirst、LoopBreaker、BurnRate、ContextGuard
- BM25/语义/依赖图/关键词多级搜索策略，无依赖时优雅降级
- attnroute savings 基于真实 Claude 转录对比 treated vs baseline 账单用量（95% CI）
- 零网络外发（no_egress.py），所有状态保存在本地

## 适用场景

- 在大型代码库上减少 Claude Code 的令牌消耗与文件搜索开销
- 压缩后自动恢复工作文件集，防止 /compact 丢失关键规则
- 团队共享多会话状态看板（board/team CLI）
- 测量上下文管理工具对实际账单的影响

## 场景标签

`编码 Agent` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L76: attnroute is a **local, zero-egress hook suite for Claude Code** that combines intelligent context routing, behavio
> L79: - **Smart context routing**: Tracks working memory with heat decay, repo-scoped co-activation learning, structural 

## 星数曲线

```mermaid
xychart-beta
    title "jeranaias/attnroute 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-19"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-20 28 → 2026-12-19 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5ce8b1612c38` · [字段定义](../../DATASET.md)*
