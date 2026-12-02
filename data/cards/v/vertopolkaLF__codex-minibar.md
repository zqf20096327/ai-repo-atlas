# vertopolkaLF/codex-minibar

⭐ 56 · Rust · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/vertopolkaLF/codex-minibar) · [官网](https://vertopolkalf.ru/codex-minibar/) · 个人维护 · 中文 README

**给 AI 订阅用户在 Windows/Linux 托盘监控各家用量限额**

Rust 编写的 Windows/Linux 系统托盘应用，从本地已认证的各家服务会话读取配额数据，在通知区显示订阅限额、五小时/周窗口、重置倒计时与用量速度。支持同一服务多账号、Home 布局自定义、成本与 token 图表、限额通知、多主题与十种语言；凭据经 DPAPI/Secret Service 本地存储，数据不离开本机。需要本地安装并登录受支持的服务，或提供 OpenRouter API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个弹窗聚合 Codex/Claude/Cursor 等 10 家订阅的配额与重置时间
- 多账号管理：每账号独立刷新间隔、标签页与独立限额
- 本地历史扫描生成成本/token 图表与按模型分解
- codex-minibar status 输出 JSON/Waybar/Polybar 格式供脚本调用

## 适用场景

- 同时订阅多家 AI 编码服务时集中查看剩余额度
- 管理同一服务的多个账号配额
- 限额重置或余量偏低时接收通知
- 在任务栏脚本中展示当前配额状态

## 场景标签

 · 领域:开发者工具/AI 服务监控

## 证据(README 行号)

> L5:  Free, open-source Windows and Linux tray companion for AI subscription usage limits with configurable tray widgets,
> L20: Codex Minibar reads quota data from locally authenticated provider sessions and keeps subscription limits and reset
> L31: credits, reset countdowns and usage pace of every enabled provider: Codex, Claude, Cursor,

## 星数曲线

```mermaid
xychart-beta
    title "vertopolkaLF/codex-minibar 星数(近 11 点)"
    x-axis ["2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02"]
    y-axis "stars" 39 --> 57
    line [42, 43, 40, 47, 49, 50, 51, 54, 55, 56, 56]
```

2026-10-30 42 → 2026-12-02 56（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `900ee4659e13` · [字段定义](../../DATASET.md)*
