# sao-coding/sightline

⭐ 20 · Rust · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/sao-coding/sightline) · 组织维护

**给 Windows 上 AI 编码代理提供窗口截图与坐标映射的 CLI**

单一 exe（命令 sight）的 Windows CLI 工具：为 AI 代理提供屏幕观察能力，包括窗口查找与截图（含被遮挡窗口与弹出菜单）、等待 UI 变化并稳定、像素到屏幕/窗口/客户区坐标的 DPI 感知映射公式，以及进程树的 CPU/内存统计。只观察不操作，点击输入由代理自身的工具完成；截图只返回文件路径以节省 token，输出单行 JSON。安装支持 PowerShell 一键脚本、手动下载 exe 或 Rust 源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 被遮挡窗口与弹出菜单的窗口级截图
- 像素到 screen/window/client 三种坐标系的映射公式，Per-Monitor DPI 感知
- --settle/--expect-change/--baseline 等待 UI 变化并稳定
- 进程树 CPU/内存采样与窗口 GIF 录制

## 适用场景

- 让 AI 代理检查桌面应用界面是否符合预期
- 代理执行点击后确认 UI 已变化并稳定再继续
- 录制窗口 GIF 作为 README 演示或测试证据
- 测量 Electron 应用等进程树的 CPU/内存占用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Eyes and a stopwatch for AI coding agents on Windows. One small exe, command `sight`.
> L12: sightline finds windows, screenshots them even when covered, waits for the UI to change and then stop
> L14: measures CPU and memory of a whole process tree. It **only observes**: it never clicks, types or

## 星数曲线

```mermaid
xychart-beta
    title "sao-coding/sightline 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-20"]
    y-axis "stars" 2 --> 21
    line [3, 15, 17, 19, 20, 20]
```

2026-11-25 3 → 2026-12-20 20（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7c5059def13e` · [字段定义](../../DATASET.md)*
