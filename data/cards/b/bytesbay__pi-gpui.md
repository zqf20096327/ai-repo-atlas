# bytesbay/pi-gpui

⭐ 316 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护 · 中文 README

**为 pi 编码 agent 提供的原生桌面 GUI（Rust/GPUI）**

用 Rust 和 GPUI（Zed 的 UI 框架）编写的 pi 编码 agent 图形客户端，无 Electron 与 webview，通过 RPC 驱动用户已有的 pi，复用其模型、扩展、技能与会话。提供多项目会话侧栏、斜杠命令、内联 shell 命令、会话树与分支、跨会话全文检索、文件标签与 git 变更标注、插件系统、SSH 远程 pi、模型登录与订阅用量显示等功能。依赖系统已安装 pi 1.4+。macOS 走 brew 或签名安装包，Linux 提供脚本安装，Windows 提供解压版，均支持应用内自更新。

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

- 通过 RPC 运行已有 pi，共享同一套模型、扩展、技能与会话
- 插件可在任意语言中为 pi 添加工具与工具调用内的实时视图
- 跨全部项目的会话搜索、会话树与消息级 fork/回退
- 支持 SSH 连接远程主机上的 pi（beta），界面含简体中文等 11 种语言

## 适用场景

- 在图形界面管理多个项目里的 pi 编码会话
- 把终端里开始的 pi 会话迁移到桌面端继续
- 通过 SSH 在笔记本上操作服务器上的 pi

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L44: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal

## 星数曲线

```mermaid
xychart-beta
    title "bytesbay/pi-gpui 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 202 --> 326
    line [212, 215, 220, 223, 227, 229, 232, 234, 237, 244, 248, 251, 254, 262, 268, 282, 283, 284, 285, 290, 295, 299, 303, 306, 309, 316]
```

2026-12-01 212 → 2026-12-30 316（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1b3323bb6987` · [字段定义](../../DATASET.md)*
