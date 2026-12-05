# bytesbay/pi-gpui

⭐ 227 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护 · 中文 README

**pi 编码 agent 的原生桌面 GUI（Rust/GPUI）**

为终端编码工具 pi 提供的原生图形界面，用 Rust 与 Zed 的 GPUI 框架构建，不含 Electron 或 webview。通过 RPC 运行用户已安装的 pi，复用其模型、扩展、技能与会话；提供项目/会话侧栏、会话树、全局会话搜索、斜杠命令、插件系统（工具调用内嵌实时视图）、主题与 git 状态面板等。支持会话从终端迁入应用（/gpui 命令或 pi-gpui:// 链接）。仅支持 macOS（Apple silicon, 13+）与 Linux（beta，需 glibc 2.35+ 与 Vulkan 驱动），不支持 Windows。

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

- 原生 GPUI 界面：16 MB 应用、约 0.4 s 启动、空闲约 75 MB 内存
- 每会话独立 pi 进程，经 RPC 复用既有模型/扩展/技能/会话
- 任意语言插件：按钮、键绑定、pi 工具及工具调用内嵌实时视图
- 支持 /gpui 命令或 pi-gpui:// 链接把终端会话迁入 GUI

## 适用场景

- 在图形界面中管理多个项目的 pi 编码会话
- 跨所有会话全文/正则搜索历史对话
- 用插件在工具调用中渲染自定义实时界面

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L37: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal

## 星数曲线

```mermaid
xychart-beta
    title "bytesbay/pi-gpui 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 249
    line [6, 24, 62, 109, 128, 159, 165, 168, 174, 175, 177, 184, 189, 194, 197, 204, 205, 209, 211, 212, 215, 220, 223, 227]
```

2026-11-08 6 → 2026-12-05 227（+221）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `36b61d63877a` · [字段定义](../../DATASET.md)*
