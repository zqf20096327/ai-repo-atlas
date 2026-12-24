# vertopolkaLF/codex-minibar

⭐ 59 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/vertopolkaLF/codex-minibar) · [官网](https://vertopolkalf.ru/codex-minibar/) · 个人维护

**托盘工具：集中监控各家 AI 订阅额度与重置时间**

以 Rust 编写、GPUI 渲染的 Windows/Linux 通知区应用，从本地已登录的各家提供商会话中读取配额数据，将订阅上限与重置时间常驻托盘显示。支持 18 个提供商标签页独立启用、多账号管理、托盘图标与任务栏小组件定制、限额通知、本地使用成本图表与多语言界面。凭据经 DPAPI 加密或直接读取 CLI 本地会话，不复制到设置文件。要求本地已安装并登录对应提供商或提供 OpenRouter API key。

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

- 聚合 18 个提供商的订阅额度、重置倒计时与用量节奏于托盘弹窗
- 多账号管理，每账号独立刷新间隔与标签页
- 本地用量扫描生成成本/Token 图表，数据不出本机
- 10 种界面语言，含简繁中文自动跟随系统

## 适用场景

- 在托盘一 glance 查看所有 AI 订阅的剩余额度和重置时间
- 限额临近或重置时收到通知
- 分析本地历史的使用成本与模型分布

## 场景标签

`LLM 可观测性` `数据分析` · 领域:效率与自动化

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `2faeacfdcb16` · [字段定义](../../DATASET.md)*
