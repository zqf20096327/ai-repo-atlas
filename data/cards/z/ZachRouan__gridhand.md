# ZachRouan/gridhand

⭐ 17 · Rust · MIT · 推送 2026-11-22 · [GitHub](https://github.com/ZachRouan/gridhand) · [官网](https://crates.io/crates/gui-tool) · 个人维护

**给 AI agent 的网格定位桌面 GUI 自动化 CLI**

零依赖的 Rust CLI，提供截图、窗口管理、鼠标与键盘控制，输入输出均为 JSON。核心机制是网格定位：在截图上叠加带标签的网格与十字准星，agent 按单元格名称点击，可递归缩放子网格提高精度，不使用像素坐标也不读取系统无障碍树。面向 Claude Code、Codex、Gemini CLI 等桌面 agent，也可作通用 GUI 自动化工具。预编译二进制、crates.io 与源码三种安装方式，Linux/macOS 需一次性平台权限设置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网格定位点击（orient → zoom → click → verify），无像素坐标
- 不依赖无障碍树，可操作游戏、canvas/WebGL、Flutter 等自绘 UI
- 纯 std Rust 手写 OS API，零外部 crate，单二进制
- 原生支持 GNOME/Wayland 与 KDE Plasma/Wayland

## 适用场景

- 让 agent 自动操作没有 CLI/API 的图形界面软件
- agent 调试 GUI 应用：点击复现 bug 并逐步截图
- 操作无障碍树缺失或不完整的应用与远程桌面

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: A cross-platform Rust CLI for GUI automation: screenshots, window management, mouse and keyboard control, strict JSO
> L19: Built for AI desktop agents (Claude Code, Codex, Gemini CLI, and friends), but it works fine as a general-purpose G
> L41: - **Grid targeting:** Overlay a labeled grid on screenshots with cyan crosshairs at each cell center. Click by cell

## 星数曲线

```mermaid
xychart-beta
    title "ZachRouan/gridhand 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-03 17 → 2027-01-01 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2623db498691` · [字段定义](../../DATASET.md)*
