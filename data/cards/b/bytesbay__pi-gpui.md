# bytesbay/pi-gpui

⭐ 237 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护

**为 pi coding agent 提供的原生桌面 GUI 客户端**

用 Rust 与 GPUI（Zed 的 UI 框架）编写的 pi coding agent 图形客户端，无 Electron、无 webview。通过 RPC 运行用户已安装的 pi，沿用其模型、扩展、技能与会话；提供多项目会话侧栏、会话树/分支、正则会话搜索、文件粘贴与图片预览、插件实时视图、每会话模型与思考级别设置、上下文用量环形指示等。通过 brew、安装脚本或 Releases 压缩包安装，支持应用内自更新；Linux 与 Windows 版本为 beta，需本机已装 pi 1.4+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 RPC 复用本机 pi 的模型、扩展、技能与会话
- 多项目多会话并行，每个会话独立 pi 进程
- 任意语言编写的插件可在工具调用中绘制实时视图
- 终端会话可通过 /gpui 命令迁移到 GUI 继续

## 适用场景

- 为 pi coding agent 提供图形界面管理多个项目的会话
- 在 GUI 中搜索、回溯和分叉历史会话分支
- 从应用内登录模型提供商并切换每会话模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L44: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal

## 星数曲线

```mermaid
xychart-beta
    title "bytesbay/pi-gpui 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 97 --> 249
    line [109, 128, 159, 165, 168, 174, 175, 177, 184, 189, 194, 197, 204, 205, 209, 211, 212, 215, 220, 223, 227, 229, 232, 234, 237, 237]
```

2026-11-12 109 → 2026-12-11 237（+128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `63029f68132e` · [字段定义](../../DATASET.md)*
