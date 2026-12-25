# Sun-Shun/OpenUsage

⭐ 6 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Sun-Shun/OpenUsage) · [官网](https://github.com/Sun-Shun/OpenUsage/releases) · 个人维护 · 中文 README

**macOS/Linux 桌面悬浮窗：汇总本地 AI 编码工具的用量**

一个置顶的轻量桌面 dock，读取本地 AI 编码工具的本地数据并集中展示用量：支持 15 种工具（Cursor、Codex、Antigravity、Claude Code、Gemini CLI、OpenCode、Cline 等），显示配额百分比、重置倒计时、费用与 token 数。机制上通过扫描各工具的本地数据库/日志/CLI 输出自动发现工具，可切换紧凑/详细视图，支持自定义 7 天预算、并行刷新与拖拽排序；可通过 JSON feed 或 Python provider 扩展新工具。Linux 需 Python 3.10+ 与 GTK3，macOS 提供 dmg 安装包（无公证）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动发现本地 AI 编码工具，无数据工具默认隐藏
- 配额进度条按 <80%/80–89%/≥90% 三档变色
- 按用量计费工具可设 7 天 USD 预算生成进度条
- JSON feed 与 Python provider 两种扩展方式

## 适用场景

- 同时使用多个 AI 编码工具时集中查看各工具配额余量
- 关注按量计费工具的花费与 token 消耗
- 团队池化配额下跟踪 Cursor 额度使用

## 场景标签

 · 领域:开发者工具/监控

## 证据(README 行号)

> L5: An always-on-top, lightweight desktop usage dock for local AI coding tools on Linux and macOS, with presentation and
> L60: |Tool|Local Detection Source|Displayed Data|

## 星数曲线

```mermaid
xychart-beta
    title "Sun-Shun/OpenUsage 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-25"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-07 3 → 2026-12-25 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `678702ab51b2` · [字段定义](../../DATASET.md)*
