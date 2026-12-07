# vertopolkaLF/codex-minibar

⭐ 55 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/vertopolkaLF/codex-minibar) · [官网](https://vertopolkalf.ru/codex-minibar/) · 个人维护

**Windows/Linux 托盘工具：聚合显示 AI 订阅用量与重置时间**

用 Rust 与 GPUI 编写的系统托盘伴侣应用，从本地已认证的 provider 会话读取配额数据，在通知区域常驻显示各订阅的套餐、五小时/周窗口、积分、重置倒计时与用量节奏。支持为每个 provider 添加多账户、独立刷新间隔，本地扫描历史生成费用与 token 图表，全部数据留在本机。要求本地安装并登录受支持的 provider CLI/桌面端，或提供 OpenRouter API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个弹窗聚合 Codex、Claude、Cursor、OpenRouter、Grok、Kiro 等 12 个 provider 的配额
- 支持单 provider 多账户管理，各账户独立限额与刷新
- 本地费用/token 图表、按模型拆分与 provider 排名，数据不出本机
- 托盘/任务栏小组件、限额通知、10 种界面语言（含简繁中文）

## 适用场景

- 不用反复登录网页就查看 Codex/Claude 订阅额度还剩多少
- 同时管理同一 provider 的多个账户并汇总配额
- 额度重置或用量吃紧时收到托盘通知
- 把配额以 JSON/Waybar 模块输出给状态栏或脚本

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L5:  Free, open-source Windows and Linux tray companion for AI subscription usage limits with configurable tray widgets,
> L20: Codex Minibar reads quota data from locally authenticated provider sessions and keeps subscription limits and reset
> L131: The app does not copy provider credentials into its ordinary settings file. It talks to the local

## 星数曲线

```mermaid
xychart-beta
    title "vertopolkaLF/codex-minibar 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-07"]
    y-axis "stars" 39 --> 57
    line [40, 47, 49, 50, 51, 54, 55, 56, 55, 55]
```

2026-11-07 40 → 2026-12-07 55（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `45387db73fc9` · [字段定义](../../DATASET.md)*
