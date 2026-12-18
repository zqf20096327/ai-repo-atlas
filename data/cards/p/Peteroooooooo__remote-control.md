# Peteroooooooo/remote-control

⭐ 540 · Rust · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Peteroooooooo/remote-control) · 个人维护 · 中文 README

**免账号跨平台远程桌面与终端工具，可接入 AI Agent 操控远端**

基于 Rust 与 iroh 的开源远控工具，覆盖 Windows/macOS/Linux 桌面互控与 Android/iOS 主控，提供最高 144 fps 4:4:4 的画面传输、双向文件传输、隐私屏、虚拟屏与 Xbox 手柄支持。连接基于 QUIC 直连，直连失败可经 EasyTier 组网或自建 rc-relay 中转（Docker 镜像部署）。免账号使用，Windows 端单 exe 双击即用。提供原生 CLI 支持远程截屏、窗口操控、终端与文件传输，并可安装 Skill 供 Claude Code/Codex 以视觉方式操控远端桌面。AGPL-3.0 许可，macOS/Linux/iOS 为测试版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨平台互控：Windows/macOS/Linux 三端互控，Android/iOS 主控
- 基于 QUIC 的弱网优化，支持自建 rc-relay 中转与网络诊断
- 原生 CLI：远程截屏、窗口定位、UI 操控、终端与文件传输
- AI 集成：一键安装 Skill 供 Claude Code/Codex 跨电脑操控桌面与跑命令

## 适用场景

- 在公司或家庭网络中远程控制自己的多台电脑
- 用手机/平板当导播台或虚拟手柄操控电脑
- 让 AI Agent 远程操作没有命令行的图形软件
- 无免费公共中转环境下自建中转实现跨网连接

## 场景标签

 · 领域:远程访问/桌面工具

## 证据(README 行号)

> L8:  开源、免账号的跨平台远程桌面、终端与 AI Agent 控制工具
> L28: - **原生 AI Agent 与命令行**：一键装好 Skill，Claude Code / Codex 就能跨电脑干两件事——**像人一样直接看屏幕点桌面软件**（截屏、识别按钮、点击输入，无需命令行），以及**远程跑命令、传

## 星数曲线

```mermaid
xychart-beta
    title "Peteroooooooo/remote-control 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 135 --> 576
    line [171, 180, 193, 200, 219, 317, 416, 540]
```

2026-12-10 171 → 2026-12-18 540（+369）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `aca4383986e1` · [字段定义](../../DATASET.md)*
