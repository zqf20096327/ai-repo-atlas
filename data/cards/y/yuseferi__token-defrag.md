# yuseferi/token-defrag

⭐ 23 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/yuseferi/token-defrag) · [官网](https://github.com/yuseferi/token-defrag) · 个人维护

**为 Claude Code/OpenCode 压缩重复上下文以降低 token 消耗的 CLI**

TokenDefrag 是一个本地运行的 CLI 工具：通过回环代理（ANTHROPIC_BASE_URL）接入 Claude Code、通过 context hook 插件接入 OpenCode，在模型读取前缩短冗长的工具输出，并可将旧对话轮折叠为摘要；重写结果被冻结并逐字节重放以保持 prompt cache 前缀命中。默认 shadow 模式仅估算不重写，live 模式需显式开启；不带遥测，凭据原样转发不记录。另支持对 Codex CLI 与 Pi 会话做只读的离线成本估算。旧轮摘要目前仅支持 Claude Code。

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

- Claude Code 经回环代理、OpenCode 经插件接入，重写均在本地进行
- 重写冻结并逐字节重放以保持 prompt cache 命中
- shadow/live 双模式，live 为 opt-in，no telemetry
- 对 Codex CLI 与 Pi 会话提供只读离线成本估算

## 适用场景

- 长时间调试或重构会话中减少重复上下文的 token 开销
- 统计与估算各 agent 会话的输入与缓存成本分布
- 在 OpenCode 中缩短大体积构建日志后再交给模型

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **Send less repeated context from Claude Code and OpenCode.**
> L242: |How TokenDefrag sees requests|A loopback proxy via `ANTHROPIC_BASE_URL`, started by `tokendefrag claude`|A plugin

## 星数曲线

```mermaid
xychart-beta
    title "yuseferi/token-defrag 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-21"]
    y-axis "stars" 8 --> 24
    line [9, 21, 20, 22, 23, 23]
```

2026-11-29 9 → 2026-12-21 23（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3957be389d53` · [字段定义](../../DATASET.md)*
