# taksyon/criticality-shell

⭐ 4 · QML · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/taksyon/criticality-shell) · 个人维护

**以核电站控制室为造型的 Hyprland 桌面 Shell，内置 Claude 助手**

基于 Quickshell（QML）与 C++/Qt 插件编写的 Hyprland 完整桌面 Shell：提供状态栏、面板、启动器、通知、锁屏、polkit agent、屏幕键盘及约三十个内置应用（文件管理器、文本编辑器、计算器、PDF 阅读器、git 控制台等），全部套用核反应堆控制室隐喻与 18 套配色。AI 部分为 Assistant 面板：通过 Claude Code CLI 接入，支持最多五个会话标签对文件操作、Markdown 回复渲染与跨标签传递。使用需 Nix flake 安装（见窗外安装节）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整桌面 Shell：栏、面板、启动器、锁屏、约三十个内置应用
- Assistant 通过 Claude Code CLI 提供，最多五个文件操作会话标签
- 核反应堆隐喻绑定真实系统读数（CPU 负载为热功率、电池为燃料棒）
- 18 套配色方案（9 深 9 浅），布局参考 Caelestia shell

## 适用场景

- 为 Hyprland 桌面装配一套整体造型的 Shell 与常用应用
- 在桌面板中直接使用 Claude Code 会话处理文件
- 用 Nix flake 管理桌面环境配置与系统更新状态

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A Hyprland desktop shell styled as a nuclear reactor control room.**
> L12: A complete desktop shell for Hyprland, written in
> L144: - **Assistant**: Claude on a plate or in a window, through the Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "taksyon/criticality-shell 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7fa0271c34c3` · [字段定义](../../DATASET.md)*
