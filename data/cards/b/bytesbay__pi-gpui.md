# bytesbay/pi-gpui

⭐ 322 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护

**给 pi 编码 agent 的原生桌面 GUI 客户端**

用 Rust 与 GPUI（Zed 的 UI 框架）编写的 pi 编码 agent 图形客户端，经 RPC 运行用户已安装的 pi，沿用其在终端使用的模型、扩展、技能与会话。提供项目/会话侧栏、斜杠命令、文件面板与 git 变更审阅、会话树、跨会话搜索、插件（可内嵌实时视图）、多语言界面（含简体中文）。应用约 25 MB，需 pi 1.4+；macOS 走 Homebrew 或签名包，Linux 脚本安装（需 glibc 2.35+ 与 Vulkan），Windows 提供 zip；Intel 与 Linux/Windows 构建标注为 beta。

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

- 原生 Rust/GPUI 实现，无 Electron 与 webview，经 RPC 驱动已有的 pi
- 插件可在工具调用中绘制实时视图（任意语言），并提供多语言界面
- 文件标签页、git 变更按行评论、Stage/Unstage、diff 分栏查看
- 可经 SSH 连接远程机器上的 pi 会话，并支持多 pi setup（如按订阅区分）

## 适用场景

- 在桌面窗口里管理多个项目的 pi 编码 agent 会话
- 查看 agent 修改的文件与 git 变更并逐行评论
- 把终端里开始 pi 会话迁移到 GUI 中继续

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L44: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal

## 星数曲线

```mermaid
xychart-beta
    title "bytesbay/pi-gpui 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 205 --> 332
    line [215, 220, 223, 227, 229, 232, 234, 237, 244, 248, 251, 254, 262, 268, 282, 283, 284, 285, 290, 295, 299, 303, 306, 309, 316, 322]
```

2026-12-02 215 → 2026-12-31 322（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `6a1642fbb09b` · [字段定义](../../DATASET.md)*
