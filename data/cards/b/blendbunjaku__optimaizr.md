# blendbunjaku/optimaizr

⭐ 272 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/blendbunjaku/optimaizr) · [官网](https://optimaizr.com) · 个人维护

**本地 CLI：为 Claude Code 等 agent 会话找出并节省浪费的 token 开销**

以 Node/CLI 形式运行的本地工具，读取 Claude Code、Codex、opencode 已有的会话日志（~/.claude、~/.codex、opencode.db），统计每次调用的 token 与缓存写入成本，展示缓存倒计时、最贵会话与冷缓存回写；guard 可在缓存过期时暂扣消息并显示代价，apply/results 对上下文压缩等改法做前后对比与验证。默认只读 token 计数，数据留在 ~/.optimaizr/。另有 VS Code 扩展与 Claude Code 插件形态。需要 Node 20.11+，opencode 1.x 历史读取需 Node 22.13+，opencode 2.0 历史尚不支持。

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

- 读取 agent 本地日志统计 token 与缓存成本，数据不出本机
- guard 在缓存过期时暂扣消息并显示重写代价
- apply/results/verify 对省钱改法做前后对比与请求重放
- 提供 CLI、VS Code 扩展与 Claude Code 插件三种形态

## 适用场景

- 统计并压缩 Claude Code 长会话的重复缓存写入开销
- 在 5 小时限额用尽前收到预警并调整节奏
- 衡量自己做的省钱改动（如改 CLAUDE.md）是否有效

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L18: shows where your tokens go, holds the expensive message before it is paid, and
> L196: Claude Code, Codex and opencode 1.x with no setup. opencode history is read
> L261: Everything runs on your machine and stays in `~/.optimaizr/`. To spot repeated

## 星数曲线

```mermaid
xychart-beta
    title "blendbunjaku/optimaizr 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 253 --> 273
    line [254, 255, 256, 257, 258, 259, 261, 262, 263, 267, 268, 269, 270, 271, 272]
```

2026-11-24 254 → 2026-12-23 272（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `65c31c075d47` · [字段定义](../../DATASET.md)*
