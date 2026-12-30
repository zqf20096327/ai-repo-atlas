# gemkids275/AIShortcuts

⭐ 15 · Swift · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/gemkids275/AIShortcuts) · [官网](https://aishortcuts.github.io/) · 个人维护

**全系统 AI 写作助手：任意应用选中文本，按热键就地校对/改写/摘要**

基于 WritingTools 的分叉项目，用 PySide6 构建，覆盖 Windows、macOS 与 Linux。用户在任意应用中选中文本后按全局热键（macOS ⌥Space，Windows/Linux Ctrl+Space），即可调用内置命令（Proofread、Rewrite、Summary、Key Points、Table 等）或自定义提示词，结果就地替换原文或进入可继续对话的响应窗口。支持每个命令单独配置 AI 提供商与快捷键、图片/文本附件、命令导入导出与备份。无遥测，文本仅发送到用户配置的提供商；可用 Ollama/MLX 本地模型全离线运行。Linux 仅支持 X11，全局热键在 Wayland 不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意应用内选中文本一键调用校对/改写/摘要等命令
- 每命令可单独指定 AI 提供商，云端与本地模型混搭
- 自定义命令管理器：拖拽排序、导入导出、整配置备份
- 支持图片与文本附件及多轮追问，界面提供 5-7 种语言

## 适用场景

- 写邮件或文档时就地校对润色，无需切换到聊天窗口
- 选中网页或视频字幕一键生成摘要与要点
- 用本地模型在离线环境下处理敏感文本
- 自定义常用提示词并跨设备共享命令配置

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Select text in any app, press a hotkey, and let AI fix, rewrite or summarize it in place.**
> L25: - **One hotkey, any app.** Select text, press the shortcut, pick a command. No copy-paste into a chat tab.
> L112: |Provider|Type|macOS|Windows / Linux|

## 星数曲线

```mermaid
xychart-beta
    title "gemkids275/AIShortcuts 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-30"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-01 14 → 2026-12-30 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e09f164202aa` · [字段定义](../../DATASET.md)*
