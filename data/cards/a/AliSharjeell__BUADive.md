# AliSharjeell/BUADive

⭐ 1,435 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/AliSharjeell/BUADive) · 个人维护

**Rust 编写的桌面自动化 Agent：语音边说边执行 Windows/macOS/Linux 任务**

用 Rust 构建的计算机使用 Agent，通过语音或文本驱动桌面任务执行。核心机制：本地命令路由识别可本地执行的指令，Windows UI Automation 提供控件列表供 Rust 直接调用，本地语音识别每约三词推送一次句子片段以支持任务中途改向；Rust 计算机视觉循环采样像素与 Sobel 边缘做变化检测，减少模型调用。模型接入方式为复用已有 CLI 订阅（Codex、Claude Code 等）或 API key，本地运行语音识别与快捷控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语音识别支持任务执行中打断与改向（Alt+Shift+Space 或 "Hey Dive" 唤醒）
- Windows UI Automation 提供控件清单，Rust 直接调用控件执行动作
- Rust CV 循环（96×54 采样、Sobel 边缘、48 tile 对比）本地检测屏幕变化，不调模型
- 复用现有 CLI 订阅：Codex、Claude Code、Antigravity、Cursor、OpenCode、Grok 等

## 适用场景

- 语音指挥电脑执行打开应用、搜索网页、操作控件等桌面任务
- 任务中途改变想法，暂停当前任务插入新任务后自动恢复
- 用已有 ChatGPT/Claude 订阅驱动桌面自动化，不另付费

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A Ultra Fast Computer Use Agent for Windows, macOS and Linux, built in Rust.**
> L57: BUA Dive saves time by deciding which work Windows can do locally and which decisions need a model. Before the firs
> L68: The voice steerer listens for partial transcripts from local speech recognition. Roughly every three words, it send

## 星数曲线

```mermaid
xychart-beta
    title "AliSharjeell/BUADive 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 132 --> 1553
    line [250, 967, 1277, 1435]
```

2026-12-28 250 → 2027-01-01 1,435（+1,185）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `e4ffbcbfc431` · [字段定义](../../DATASET.md)*
