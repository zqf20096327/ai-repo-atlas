# vertopolkaLF/codex-minibar

⭐ 58 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/vertopolkaLF/codex-minibar) · [官网](https://vertopolkalf.ru/codex-minibar/) · 个人维护

**让开发者免登录监控 AI 订阅用量限额的托盘工具**

Rust 编写的 Windows/Linux 托盘伴随应用，从本地已认证的提供商（Codex、Claude、Cursor 等）会话读取配额数据，在通知区以弹窗、托盘图标与任务栏小部件展示订阅限额、重置倒计时与用量节奏。支持多提供商多账户、限额/更新通知、本地费用与 token 统计图表、多语言界面。限制：需要本地安装并登录相应提供商 CLI/桌面端，浏览器会话访问不被使用；README 未给出源码构建步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个弹窗汇总 12 个提供商的订阅配额、重置倒计时与用量节奏
- 可配置托盘图标与 Windows 任务栏小部件（环、条、拨盘等）
- 本地用量历史与费用/token 图表，数据保留在本机
- 支持 10 种语言界面，含简繁中文

## 适用场景

- 同时订阅多个 AI 编码工具时统一查看剩余额度
- 限额重置或用量偏低时接收通知
- 本地统计各模型 token 消耗与花费

## 场景标签

 · 领域:开发者工具/桌面监控

## 证据(README 行号)

> L5:  Free, open-source Windows and Linux tray companion for AI subscription usage limits with configurable tray widgets,
> L20: Codex Minibar reads quota data from locally authenticated provider sessions and keeps subscription limits and reset
> L31: credits, reset countdowns and usage pace of every enabled provider: Codex, Claude, Cursor,

## 星数曲线

```mermaid
xychart-beta
    title "vertopolkaLF/codex-minibar 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 49 --> 59
    line [50, 51, 54, 55, 56, 55, 56, 57, 58, 58]
```

2026-11-25 50 → 2026-12-24 58（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `2b1c2de185c1` · [字段定义](../../DATASET.md)*
