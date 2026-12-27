# bytesbay/pi-gpui

⭐ 306 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护 · 中文 README

**pi 编码 agent 的原生 GUI 客户端，Rust/GPUI 编写**

为 pi 编码 agent 提供的原生桌面图形界面，用 Rust 与 GPUI（Zed 的 UI 框架）编写，无 Electron 与 webview；应用通过 RPC 运行用户已安装的 pi，沿用其模型、扩展、技能与会话。功能覆盖多项目多会话管理、斜杠命令、文件面板与 git 变更视图、会话树/分支、@文件引用、图片粘贴、SSH 远程 pi、任意语言插件等。依赖 pi 1.4 或更新版本；macOS 13+、Linux 需 glibc 2.35 与 Vulkan，Intel 构建与 Linux/Windows 版为 beta。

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

- 以 RPC 方式运行已有 pi，共享终端中的模型、扩展、技能与会话
- 多项目并行会话、会话树分支与全项目会话搜索
- 插件系统支持任意语言，可在工具调用中绘制实时视图
- 通过 pi 登录模型提供商，支持 SSH 远程 pi 作为项目

## 适用场景

- 在图形界面中管理 pi 编码 agent 的多个项目会话
- 把终端里开始的 pi 会话迁移到 GUI 继续工作
- 通过 SSH 在笔记本上操控服务器上的 pi 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L44: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal

## 星数曲线

```mermaid
xychart-beta
    title "bytesbay/pi-gpui 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 200 --> 315
    line [209, 211, 212, 215, 220, 223, 227, 229, 232, 234, 237, 244, 248, 251, 254, 262, 268, 282, 283, 284, 285, 290, 295, 299, 303, 306, 306]
```

2026-11-28 209 → 2026-12-27 306（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3e4b10748f52` · [字段定义](../../DATASET.md)*
