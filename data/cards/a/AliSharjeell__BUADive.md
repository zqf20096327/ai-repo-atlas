# AliSharjeell/BUADive

⭐ 1,435 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/AliSharjeell/BUADive) · 个人维护

**Rust 编写的桌面操作 Agent：语音操控电脑执行任务**

面向 Windows/macOS/Linux 的计算机使用 Agent，用 Rust 实现。用户按快捷键或说唤醒词下达指令，Agent 通过本地命令路由、Windows UI Automation 控件列表、本地视觉循环（96×54 像素采样、Sobel 边缘、48 块瓦片比较）执行桌面任务，模型仅负责规划与校验。模型接入方式为复用已有订阅的 CLI（Codex/Claude Code 等）或 API key，语音识别在本地运行，任务可被语音中途打断并恢复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地命令路由 + UI Automation + 本地 CV 变化检测，减少模型调用
- 本地语音识别的边说边改（约每三个词推送一次句中转录）
- 复用现有订阅：接入 Codex、Claude Code、Antigravity、Cursor 等 CLI 账号
- 任务可中断、嵌套恢复，支持'撤销上一条任务'语义

## 适用场景

- 用语音让电脑代为打开应用、点击按钮等桌面操作
- 让 Agent 按描述逐步绘制或操作界面并自动校验
- 在已有 ChatGPT/Claude 订阅下驱动桌面自动化而无需另付费用

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A Ultra Fast Computer Use Agent for Windows, macOS and Linux, built in Rust.**
> L7: Speak while it works. Change your mind mid-task. See every move.
> L77: BUA Dive saves time by deciding which work Windows can do locally and which decisions need a model. Before the firs

## 星数曲线

```mermaid
xychart-beta
    title "AliSharjeell/BUADive 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 132 --> 1553
    line [250, 967, 1277, 1435, 1435]
```

2026-12-28 250 → 2027-01-02 1,435（+1,185）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `91a84bdd98b8` · [字段定义](../../DATASET.md)*
