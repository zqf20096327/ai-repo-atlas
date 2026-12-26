# bytesbay/pi-gpui

⭐ 306 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护 · 中文 README

**pi 编码代理的原生 GUI 客户端，Rust+GPUI 构建**

为 pi coding agent 提供的原生桌面图形界面，用 Rust 和 Zed 背后的 GPUI 框架编写，无 Electron、无 webview。应用通过 RPC 运行用户已安装的 pi，复用其模型、扩展、技能与会话；支持多项目多会话并行、会话树/分支/回退、文件标签与 git 变更面板、跨会话搜索、SSH 远程 pi、任意语言插件（可在工具调用中绘制实时视图）。要求 pi 1.4+，macOS 13+、Linux（glibc 2.35+、Vulkan）与 Windows（beta）。提供应用内更新与 11 种界面语言。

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

- 通过 RPC 驱动已有 pi，复用相同模型、扩展、技能与会话
- 会话树、分支回退与跨项目全量会话搜索
- 任意语言插件系统，可在工具调用中嵌入实时视图
- SSH 连接远程 pi 作为普通项目使用（beta）

## 适用场景

- 在图形界面中管理多个项目的 pi 编码会话
- 从终端把已开始的会话迁移到 GUI 继续
- 通过 SSH 操作远程机器上的 pi 代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L44: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a4e7300f20be` · [字段定义](../../DATASET.md)*
