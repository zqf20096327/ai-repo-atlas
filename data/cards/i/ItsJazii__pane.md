# ItsJazii/pane

⭐ 101 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/ItsJazii/pane) · [官网](https://trypane.xyz) · 个人维护 · 中文 README

**Windows 托盘应用：集中追踪 24 家 AI 订阅的用量与额度**

Tauri v2 应用，用 Rust 核心 + TypeScript UI 构建的 Windows 系统托盘程序。读取 Claude Code、Codex CLI 等工具留在本地的凭据文件或用户粘贴的 API key，定期调用各厂商自己的 usage API，聚合展示会话余量、周窗口、重置时间与额度进度条；同时扫描本地 CLI 请求日志，按实时模型单价折算今日/30 天花费环形图，并给出按消耗速率的外推告警。全部数据处理留在本机，无账号。安装途径包括 winget、PowerShell 脚本、.exe 安装包与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地 CLI 凭据文件发现账号，多账号各出一张卡片
- 按实时模型单价（LiteLLM/models.dev/OpenRouter 等）折算本地花费
- 带重置窗口的额度进度条与耗速外推告警（amber/red + Windows 通知）
- 覆盖 24 个 provider，支持 Claude/Codex 多账号与银行化重置额度

## 适用场景

- 同时订阅多个 AI 编码工具时统一查看各计划余量与重置时间
- 监控每日/30 天 AI 花费并按模型拆分
- 在额度耗尽前收到 pace 告警，避免任务中途撞限

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L5: **Pane tracker: all your AI plans and subscriptions in one Windows tray.**
> L26: Pane puts all of them in one place, in your system tray, refreshed every few
> L100: Pane is a small Tauri v2 app: a Rust core doing the data work, a vanilla

## 星数曲线

```mermaid
xychart-beta
    title "ItsJazii/pane 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 91 --> 103
    line [93, 92, 93, 94, 96, 97, 99, 100, 101, 102, 101, 101]
```

2026-11-24 93 → 2026-12-23 101（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1201eec54f1b` · [字段定义](../../DATASET.md)*
