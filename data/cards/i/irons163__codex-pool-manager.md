# irons163/codex-pool-manager

⭐ 49 · Swift · 推送 2026-11-06 · [GitHub](https://github.com/irons163/codex-pool-manager) · 个人维护 · 中文 README

**macOS 应用：统一管理多个 Codex/OpenAI 账号并快速切换**

面向在 macOS 上同时持有多个 Codex/OpenAI OAuth 账号的用户：提供账号池的增删改、分组与去重统计，三种切换模式（Intelligent 按剩余额度与阈值自动选号、Manual 固定、Focus 钉住当前），支持从 Codex/OpenAI 端点同步用量、本地 auth.json 发现导入、JSON 快照备份恢复，以及菜单栏与桌面小组件状态展示。用量分析读取本地 Codex sessions 元数据，仅保留 token 事件元数据，不存储会话内容与凭据；API Key 中转账号不参与自动切换。提供 DMG 安装包与 Xcode 源码构建两条路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种切换模式与基于剩余额度/阈值的自动轮换策略
- 本地发现 ~/.codex/auth.json 等 OAuth 凭据并导入管理
- 菜单栏与桌面小组件实时显示剩余额度与重置时间
- 读取本地 sessions 元数据生成用量分析、热力图与费用估算

## 适用场景

- 在多个 Codex 账号间自动轮换避免单账号额度耗尽
- 通过仪表盘跟踪每个账号的配额与重置时间线
- 导出用量分析数据用于外部报表

## 场景标签

 · 领域:AI 工具/账号管理

## 证据(README 行号)

> L5: Codex Pool Manager is a macOS app for operating a pool of Codex/OpenAI OAuth accounts from one control panel.
> L9: - switch the active auth account quickly,
> L194: Codex Pool Manager can add an API Key / Relay account for Codex CLI custom providers. Relay accounts write a provi

## 星数曲线

```mermaid
xychart-beta
    title "irons163/codex-pool-manager 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 47 --> 50
    line [48, 49, 48, 49, 49]
```

2026-10-29 48 → 2026-12-01 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ef363fd77538` · [字段定义](../../DATASET.md)*
