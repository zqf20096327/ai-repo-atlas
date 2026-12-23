# bytesbay/pi-gpui

⭐ 295 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护 · 中文 README

**pi coding agent 的原生桌面 GUI 客户端**

用 Rust 与 GPUI（Zed 的 UI 框架）编写的 pi coding agent 图形客户端，无 Electron、无 webview，通过 RPC 运行用户已安装的 pi，复用其模型、扩展、技能与会话。功能覆盖多项目多会话管理、斜杠命令、会话树与分支、会话全文搜索、文件面板、插件系统、按会话模型切换与上下文用量显示。依赖 pi 1.4+，提供 macOS/Linux/Windows 安装包并支持应用内自动更新。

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

- 通过 RPC 运行已有 pi，可把终端会话经 /gpui 命令迁入应用
- 会话树、分支 fork、跨项目全文搜索与内联扩展问题交互
- 任意语言编写插件，可在工具调用中绘制实时视图
- 界面支持含简体中文在内的 11 种语言

## 适用场景

- 为终端里的 pi 会话提供图形界面并保留既有模型与扩展配置
- 在多个项目间并行管理多个 coding agent 会话
- 以图形方式查看会话树、上下文用量与 token 统计

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L44: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `27be4ea7da32` · [字段定义](../../DATASET.md)*
