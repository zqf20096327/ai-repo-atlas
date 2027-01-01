# bytesbay/pi-gpui

⭐ 322 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护 · 中文 README

**为 pi coding agent 提供的原生桌面 GUI 客户端**

用 Rust 与 GPUI（Zed 的 UI 框架）编写的 pi coding agent 图形界面，无 Electron、无 webview，通过 RPC 驱动用户已有的 pi，沿用终端中的模型、扩展、技能与会话。功能覆盖多项目多会话侧边栏、斜杠命令与技能插入、git 变更面板与逐行评论、文件标签、会话树/分叉/全局搜索、ssh 远程 pi、插件系统（可在工具调用中绘制实时视图）、上下文用量环与令牌速率显示。需 pi 1.4+；Intel 版、Linux 与 Windows 版为 beta。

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

- Rust+GPUI 原生实现，README 称占用约 25 MB 磁盘、空闲约 75 MB 内存
- 从终端会话无缝迁移：/gpui 命令或 pi-gpui:// 链接打开同一会话
- 插件可跨语言提供按钮、键绑定、pi 工具与工具调用内的实时视图
- ssh 连接服务器上的 pi 作为项目，支持 11 种界面语言

## 适用场景

- 用图形界面管理多个项目中的 pi coding agent 会话
- 在 GUI 中查看 git 变更、逐行评论并发送给 pi
- 把终端里开始的 pi 会话迁移到桌面客户端继续
- 通过 ssh 管理远程机器上的 pi 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L44: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal

## 星数曲线

```mermaid
xychart-beta
    title "bytesbay/pi-gpui 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 210 --> 332
    line [220, 223, 227, 229, 232, 234, 237, 244, 248, 251, 254, 262, 268, 282, 283, 284, 285, 290, 295, 299, 303, 306, 309, 316, 322, 322]
```

2026-12-03 220 → 2027-01-01 322（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `339fd4de278a` · [字段定义](../../DATASET.md)*
