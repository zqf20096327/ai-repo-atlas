# AnubhavChaturvedi-GitHub/PC-Automation

⭐ 41 · Python · 推送 2027-01-01 · [GitHub](https://github.com/AnubhavChaturvedi-GitHub/PC-Automation) · [官网](https://www.youtube.com/@NetHyTech) · 个人维护

**让 AI agent 控制 macOS 的单文件 Python 自动化 CLI**

单文件 Python 工具，提供 20 条终端命令，覆盖音量/亮度调节、应用启停激活、浏览器标签、YouTube 播放与字幕、媒体控制、键盘输入、剪贴板、截图与麦克风/扬声器测试。命令底层调用 macOS 自带的 osascript、open、say、pmset，输出纯文本或 JSON 及退出码。任何按键类命令支持 --dry-run 先打印 AppleScript 再由用户确认执行。依赖 macOS 与 Python 3.9+，无需安装额外包；按键需辅助功能权限，截图需屏幕录制权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件、零依赖，20 条命令覆盖音量/应用/浏览器/媒体/键盘/截图/硬件测试
- --dry-run 打印确切 AppleScript，按键前可预览
- 以 Claude Code skill 形式提供（clone 到 ~/.claude/skills/）
- doctor 子命令检测可用功能与缺失权限，不做更改

## 适用场景

- 让 Claude Code 等 agent 通过终端命令操作 Mac（开应用、调音量、截图）
- 自动化浏览器标签与媒体播放控制
- 命令行下做麦克风/扬声器/电池等硬件状态测试

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: PC-Automation: Hands for your AI. One Python file that lets an AI agent, or you, control a Mac from the terminal.
> L42: ## Use it with Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "AnubhavChaturvedi-GitHub/PC-Automation 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-12-03 41 → 2027-01-02 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ac665506c698` · [字段定义](../../DATASET.md)*
