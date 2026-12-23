# bytesbay/pi-gpui

⭐ 295 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护 · 中文 README

**pi 编码 agent 的原生桌面 GUI（Rust/GPUI）**

用 Rust 与 GPUI（Zed 的 UI 框架）编写的 pi coding agent 桌面客户端，无 Electron/webview，通过 RPC 运行用户已装的 pi，复用其模型、扩展、技能与会话。功能覆盖多项目多会话侧边栏、斜杠命令、会话树与分支、文件标签、@文件引用、图片/文件粘贴、插件（任意语言）、按会话选择模型与思考等级、模型商登录入口及 token 用量显示。安装需本机已有 pi 1.4+，提供应用内自动更新。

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

- Rust+GPUI 原生实现，无需 Electron/webview，通过 RPC 驱动已有 pi
- 多项目/多会话并行，每个会话独立运行一个 pi 实例
- 会话树、分支回退/分叉、全项目会话搜索（⌘⇧F）
- 插件可在任意语言下为 pi 添加工具与工具调用内的实时视图

## 适用场景

- 在桌面 GUI 中管理多个项目的 pi 编码会话
- 把终端里开始的 pi 会话迁移到图形界面继续
- 按项目隔离 pi 配置（如不同 Claude 订阅的账号与扩展）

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
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 184 --> 305
    line [194, 197, 204, 205, 209, 211, 212, 215, 220, 223, 227, 229, 232, 234, 237, 244, 248, 251, 254, 262, 268, 282, 283, 284, 285, 290, 295]
```

2026-11-24 194 → 2026-12-23 295（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5edfab219fd1` · [字段定义](../../DATASET.md)*
