# yuseferi/token-defrag

⭐ 29 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yuseferi/token-defrag) · [官网](https://github.com/yuseferi/token-defrag) · 个人维护

**为 Claude Code/OpenCode 压缩重复上下文、降低 token 消耗的本地代理 CLI**

以本地代理与 CLI 形式运行的工具：在请求发送给模型前压缩冗长的工具输出、合并重复内容、按需将较旧对话轮次折叠为摘要，并保留原始输出用于恢复；API 校验失败时用原始请求重试。默认 shadow 模式只估算不改写，live 模式需显式开启。支持 Claude Code 与 OpenCode 的在线改写，另可对 Codex CLI 与 Pi 做离线只读成本估算；凭据原样转发、不记录不存储，无遥测。旧轮摘要目前仅 Claude Code 支持。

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

- 本地代理压缩工具输出与旧轮次，凭据不记录、无遥测
- tokendefrag estimate 对 Claude Code/OpenCode/Codex/Pi 历史做只读成本估算
- stats 报告缓存读写分解与跳过原因，金额按列表价估算
- shadow 模式为默认，live 改写需 opt-in

## 适用场景

- 长调试或重构会话中减少重复上下文发送
- 统计并比较不同 agent 会话的输入与缓存成本
- 用合成基准与 mock 评测复现改写机制的效果

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L6: **The Claude Code proxy runs on your machine.** Requests go to your configured provider or gateway, not to a TokenDe
> L50: tokendefrag claude --live         # run Claude Code with rewriting enabled for this session
> L191: Run `tokendefrag estimate` to see the breakdown for your own history. It reads the last 30 days of

## 星数曲线

```mermaid
xychart-beta
    title "yuseferi/token-defrag 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 7 --> 31
    line [9, 21, 20, 22, 23, 24, 29, 29]
```

2026-11-29 9 → 2026-12-28 29（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `590b475b86ea` · [字段定义](../../DATASET.md)*
