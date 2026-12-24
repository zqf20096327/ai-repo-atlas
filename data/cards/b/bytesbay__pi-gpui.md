# bytesbay/pi-gpui

⭐ 299 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护 · 中文 README

**为 pi coding agent 提供的 Rust 原生桌面 GUI 客户端**

用 Rust 和 GPUI（Zed 的 UI 框架）编写的 pi coding agent 图形界面，不依赖 Electron 或 webview，通过 RPC 运行用户已有的 pi，共享终端中的模型、扩展、技能与会话。功能包括多项目会话侧栏、斜杠命令、会话树与分叉、文件标签与 git 变更标记、全局会话搜索、上下文用量环、插件系统等。应用体积约 25 MB，支持自动更新；macOS 为正式支持，Linux 与 Windows（x86_64）为 beta。需要本机已安装 pi 1.4+。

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

- 通过 RPC 运行已有 pi，共享模型、扩展、技能与会话
- 多项目会话并行运行，会话树导航与分叉
- 插件可在工具调用中绘制实时视图（任意语言）
- 11 种界面语言，包括简体中文

## 适用场景

- 为日常使用 pi coding agent 提供桌面图形界面
- 在多个项目间并行管理 coding agent 会话
- 把终端中开始的 pi 会话迁移到 GUI 继续

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L44: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal

## 星数曲线

```mermaid
xychart-beta
    title "bytesbay/pi-gpui 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 187 --> 309
    line [197, 204, 205, 209, 211, 212, 215, 220, 223, 227, 229, 232, 234, 237, 244, 248, 251, 254, 262, 268, 282, 283, 284, 285, 290, 295, 299]
```

2026-11-25 197 → 2026-12-24 299（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `504aab74a196` · [字段定义](../../DATASET.md)*
