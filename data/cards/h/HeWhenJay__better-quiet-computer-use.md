# HeWhenJay/better-quiet-computer-use

⭐ 4 · C# · MIT · 推送 2026-12-25 · [GitHub](https://github.com/HeWhenJay/better-quiet-computer-use) · 个人维护 · 中文 README

**面向 MCP AI agent 的无打扰静默桌面与浏览器自动化工具套件**

为任意兼容 MCP 的 AI agent 提供 macOS 与 Windows 10/11 上的后台桌面控制工具集：通过原生辅助功能接口（AXUIElement/UIAutomation）与窗口定向事件驱动控件，避免抢占前台焦点或物理鼠标；附带屏外/虚拟显示器沙箱、免扩展的宿主浏览器 CDP 附加、Gemini Web/Desktop 控制、多窗口画中画预览、离线 OCR，以及统一 CLI 与 Python/TS SDK。安装方式为 git clone 后运行各平台安装脚本编译原生二进制并生成 MCP 配置。macOS 需授予辅助功能与录屏权限；可选的 gemini-desktop 桥接仅在检测到 macOS Gemini.app 时启用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个对称原生桌面控制工具（macOS AXUIElement / Windows UIAutomation）
- 零依赖编译：macOS 用 Xcode CLT，Windows 用内置 .NET csc.exe；MCP 服务无需 npm install
- 屏外/虚拟显示器沙箱与按需 VM/沙盒隔离（默认关闭）
- 免扩展附加宿主 Chrome/Edge/Safari/Brave 的 CDP 浏览器控制

## 适用场景

- 让 Claude Code/Cursor 等 agent 在不干扰前台工作的情况下操作桌面应用
- 在屏外沙箱窗口中自动化 GUI 与浏览器任务
- 对后台窗口进行截图与离线 OCR 定位元素

## 场景标签

`GUI 自动化` `浏览器自动化` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L5: Zero-intrusion, cross-platform (**macOS & Windows 10/11**) silent Computer Use suite for **any MCP-compatible AI age
> L89: Clone into any directory you prefer, run the OS install script, and register the generated standard MCP servers in 

## 星数曲线

```mermaid
xychart-beta
    title "HeWhenJay/better-quiet-computer-use 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `4589d9a0beb0` · [字段定义](../../DATASET.md)*
