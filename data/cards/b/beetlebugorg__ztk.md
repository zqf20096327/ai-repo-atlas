# beetlebugorg/ztk

⭐ 6 · Zig · BSD-2-Clause · 推送 2026-12-30 · [GitHub](https://github.com/beetlebugorg/ztk) · [官网](https://beetlebug.org/ztk/) · 个人维护

**供 AI agent 查看与操作的 Tk 兼容 GUI 工具包**

以 Zig 重写的 Tk 兼容 GUI 工具包，基于 ztcl 解释器运行 Tcl/Tk 脚本，用各平台原生图形栈渲染（macOS AppKit/Metal、Windows Win32/Direct3D 12、Linux Wayland、Web WebGPU），一份脚本可跑桌面、iOS、Android 与网页，样式由 CSS 控制。面向 agent 使用：提供让 agent 看到窗口、读取控件并点击的工具，无头环境可用；URL 应用在沙箱运行，`ztk bundle` 一条命令打包各平台。项目声明代码、测试与文档由 AI agent 编写，处于实验阶段，尚未与 Tk 完全兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一份 Tcl/Tk 脚本运行于桌面、手机与网页六类平台
- 面向 agent 的无头访问工具：可见窗口、读控件、可点击
- URL 应用沙箱运行，无文件/网络/进程访问
- `ztk bundle` 一条命令输出各桌面与手机平台应用

## 适用场景

- 用一份脚本同时交付桌面与移动端应用
- 让 AI agent 直接操作 GUI 进行测试或自动化
- 开发信息看板、自助终端等全屏触控应用
- 从 Rust/Go/JavaScript 编译为 WebAssembly 后打开 ztk 窗口

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Modern Tk for every screen.** Write one script. Get a fast, smooth app for desktop, phone, and the web.
> L45: - **Made for agents.** An agent can see the window, read each widget, and click in it, with no display.
> L94: **This project is 100% AI-driven, on purpose.** AI agents write the code, the tests, and the docs. A person sets th

## 星数曲线

```mermaid
xychart-beta
    title "beetlebugorg/ztk 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-16", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-05 3 → 2026-12-31 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f0c9dc8742a7` · [字段定义](../../DATASET.md)*
