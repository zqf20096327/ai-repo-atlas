# bytesbay/pi-gpui

⭐ 306 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护 · 中文 README

**为 pi 编码 agent 提供原生桌面 GUI 的 Rust 客户端**

用 Rust 与 GPUI（Zed 的 UI 框架）编写的 pi 编码 agent 图形界面，无 Electron、无 webview，通过 RPC 运行用户已安装的 pi，复用其模型、扩展、技能与会话。功能涵盖多项目多会话侧栏、斜杠命令与技能调用、会话树与分支、跨会话搜索、文件标签与 git 变更标记、插件系统、SSH 远程 pi 接入、模型登录与上下文用量显示。要求 pi 1.4+，支持 macOS/Linux/Windows（后两者 beta）。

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

- GPUI 原生界面，占用约 25 MB 磁盘、空闲约 75 MB 内存
- 通过 RPC 复用已有 pi 的模型、扩展、技能与会话
- 支持 SSH 连接远程 pi 作为普通项目使用（beta）
- 任意语言编写的插件可在工具调用内渲染实时视图

## 适用场景

- 在图形界面管理多个项目的 pi 编码会话
- 把终端里开始的 pi 会话迁移到桌面继续
- 为不同项目配置独立的 pi 账户与设置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L44: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal
> L62: - Projects and their pi sessions in a sidebar. Every open session runs its own pi, so switching never stops work.

## 星数曲线

```mermaid
xychart-beta
    title "bytesbay/pi-gpui 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 195 --> 316
    line [205, 209, 211, 212, 215, 220, 223, 227, 229, 232, 234, 237, 244, 248, 251, 254, 262, 268, 282, 283, 284, 285, 290, 295, 299, 303, 306]
```

2026-11-27 205 → 2026-12-26 306（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `07a821301bca` · [字段定义](../../DATASET.md)*
