# saeedkolivand/claude-usage-streamdeck-plugin

⭐ 23 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/saeedkolivand/claude-usage-streamdeck-plugin) · [官网](https://claude-usage.iamsaeed.dev/) · 个人维护

**在 Stream Deck 按键上显示 Claude 用量与本地成本**

面向 Elgato Stream Deck 硬件的插件，通过读取 Claude Code 的 oauth/usage 端点显示 5 小时会话与每周限额（百分比、环形仪表、重置倒计时、燃尽率），并读取本地 JSONL 转录统计 token 与成本、生成 7 天柱状图。每个按键可配置一种指标，60 秒自动轮询，按键可强制刷新；另输出 stats.json 供 OBS 与脚本使用。运行需官方 Stream Deck app 7.6+（自带 Node 运行时），支持 Windows 10+/macOS 12+，不支持 Linux 运行（但源码构建可在 Linux 进行）；使用前需在本机登录过 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话/每周/按模型限额仪表与燃尽率预测，超阈值按键闪烁提示
- 读取本地 JSONL 转录统计 token 与成本，含 7 天柱状图
- Stream Deck + 触控条拨轮与 Neo infobar 专用动作
- 每 60 秒写出 stats.json 机器可读文件供 OBS/脚本使用

## 适用场景

- 在 Stream Deck 按键上一屏监控 Claude Code 会话与每周限额
- 跟踪本机 Claude Code 的 token 消耗与美元成本
- 用 OBS 叠加层展示实时的用量与燃尽率数据

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Stream Deck keys that show your **live Claude usage limits** and your **local
> L49: Every poll also writes `~/.claude-usage/stats.json` — all profiles' live
> L55: **To run:** the official Elgato Stream Deck app

## 星数曲线

```mermaid
xychart-beta
    title "saeedkolivand/claude-usage-streamdeck-plugin 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-21"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-22 22 → 2026-12-21 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dfce20bc3726` · [字段定义](../../DATASET.md)*
