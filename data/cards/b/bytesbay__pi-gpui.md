# bytesbay/pi-gpui

⭐ 322 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护 · 中文 README

**pi 编码 agent 的原生 Rust 桌面 GUI（跨三平台）**

用 Rust 与 GPUI（Zed 的 UI 框架）编写的 pi 编码 agent 图形界面，非 Electron、无 webview，通过 RPC 运行用户已装的 pi，沿用其模型、扩展、技能与会话。提供项目/会话侧栏、斜杠命令、技能调用、文件与 git 面板、会话树与分支、终端标签、ssh 远程 pi、插件系统与用量显示。macOS 提供 brew 安装包，Linux/Windows 为 beta；需 pi 1.4+，Linux 需 glibc 2.35+ 与 Vulkan 驱动。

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

- 原生 Rust/GPUI 实现，通过 RPC 驱动已有 pi，占用约 25 MB 磁盘/75 MB 空闲内存
- 会话树、任意消息分叉、跨项目会话搜索与 @file/@session 引用
- 任意语言插件系统，可在工具调用中绘制实时视图（示例运行 DOOM）
- 经 ssh 连接服务器上的 pi 作为项目使用，支持 `/gpui` 将终端会话迁入 GUI

## 适用场景

- 为终端里的 pi agent 提供桌面图形会话管理
- 在一个窗口里同时查看代码变更、运行测试并与 agent 对话
- 通过 ssh 在本机 GUI 中操作远程服务器上的 pi 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L46: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal
> L90: - Log pi in to model providers from the app: Settings → Model providers, or `/login` in a chat. pi's own `pi auth l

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ada6d12798a0` · [字段定义](../../DATASET.md)*
