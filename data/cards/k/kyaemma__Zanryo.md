# kyaemma/Zanryo

⭐ 3 · Rust · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/kyaemma/Zanryo) · 个人维护

**监控 AI 订阅配额余量与重置时间的桌面/自托管工具**

Zanryo 跟踪 Codex、Claude Code、Antigravity、Grok Build 订阅的配额窗口（如 5 小时、7 天），保留历史并在用尽前通过 Discord 或 Telegram 告警，读取来源为各 provider 的 CLI 且不运行模型轮次。分两种形态：Desktop 为托盘应用，本地存 30 天历史；Hub 为可选自托管服务（SQLite、默认 90 天、无私有 TLS），关机后仍持续采集与告警。项目处于早期开发阶段，Windows 为已测试平台，macOS 不支持，需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 provider CLI 读取订阅限额，不运行模型轮次
- 多窗口配额倒计时与历史统计、活动时间线
- Discord/Telegram 告警，可按来源设阈值
- 自托管 Hub 支持访问键私有空间，无官方云

## 适用场景

- 集中查看多个 AI 订阅的剩余配额与重置时间
- 关机期间由自托管 Hub 持续采集并在临期前收到告警
- 团队通过访问键划分私有空间共享监控

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L4:  AI subscription quota monitoring for Codex, Claude Code, Antigravity and Grok Build,
> L17: Zanryo answers one question: **how much of your AI subscription is left, and when does it reset?**
> L50: Zanryo asks each provider’s CLI for your subscription limits, without running a model turn. Desktop and the Hub can

## 星数曲线

```mermaid
xychart-beta
    title "kyaemma/Zanryo 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a7241adf73ac` · [字段定义](../../DATASET.md)*
