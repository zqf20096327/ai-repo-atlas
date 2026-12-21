# Harusame64/desktop-touch-mcp

⭐ 28 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Harusame64/desktop-touch-mcp) · [官网](https://harusame64.github.io/desktop-touch-mcp/) · 个人维护 · 中文 README

**让 LLM 客户端安全操控 Windows 桌面应用的 MCP 服务器**

面向 Windows 10/11 的 computer-use MCP 服务器，通过 MCP 协议向 Claude、Cursor 等 MCP 客户端暴露 32 个工具：截图、UI Automation 元素读取、Chrome CDP、键鼠输入与终端操作。核心机制是 discover-then-act 语义定位（返回短租约实体而非像素坐标）与每次动作前的感知守卫（校验目标窗口身份与边界），并提供 Key Locker 凭据自动填充、Rust 原生 UIA 引擎与 PowerShell 回退。macOS 14+ 为受限预览（仅 4 个工具），要求 Node.js v20+ 与 .NET 10 Desktop Runtime。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- discover-then-act 语义实体定位，避免像素坐标猜测
- per-action 感知守卫在输入前校验窗口身份与边界，拒绝不可执行动作并说明原因
- Rust 原生 UIA 引擎（COM 调用），不可用时透明回退 PowerShell
- Key Locker 以 DPAPI 加密存储凭据，自动填充 ssh/sudo 密码提示

## 适用场景

- 让 Claude/Cursor 自动操作本机 Notepad、Excel、Chrome、终端等应用
- 自动化 UIA 不可见的应用（游戏、RDP），借助 OCR 与 Set-of-Marks 回退
- 终端中运行 ssh/sudo 时自动填充本地加密保存的凭据

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: > **Computer-use MCP server for Windows.** Lets Claude, Cursor, or any MCP client see and operate your Windows 10/11
> L13: 32 tools, native Rust engine (UIA in 2 ms), zero-config PowerShell fallback, full CJK support, MIT licensed. Add th

## 星数曲线

```mermaid
xychart-beta
    title "Harusame64/desktop-touch-mcp 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-04", "2026-12-21"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-22 26 → 2026-12-21 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `acdfeb1ad1c1` · [字段定义](../../DATASET.md)*
