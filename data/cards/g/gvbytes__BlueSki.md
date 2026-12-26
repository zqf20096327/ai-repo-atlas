# gvbytes/BlueSki

⭐ 42 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/gvbytes/BlueSki) · [官网](https://blueski.gvbytes.com) · 个人维护

**macOS 原生语音/文字助手，用口头指令操作 Mac**

Blueski 是约 9 MB 的原生 macOS 应用（Swift + Rust），基于 AppKit/SwiftUI、ScreenCaptureKit、Apple Vision、Accessibility API 和 15 工具的 Rust MCP 服务器构建，无 Electron 和 Python 运行依赖。用户按住 Option+Space 语音或文字下达指令，简单操作（开应用、滚动、窗口平铺等）在本地直接执行，复杂任务调用所选模型并流式执行动作；截图出机前遮蔽敏感信息，提供 Drive/Background/Guide/Dry-run 四种执行模式与 Private Session、Unleash 开关。模型接入部分尚未全部实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地命令不触模型，配合 ScreenCaptureKit 实时帧队列处理复杂任务
- 15 工具 Rust MCP 服务器内置于 app，供其他 MCP 客户端复用同一权限与安全检查
- 四种执行模式（Drive/Background/Guide/Dry-run）与截图脱敏、双层安全检查
- 语音默认用端上 Apple Speech，可经脚本切换本地 Whisper

## 适用场景

- 用语音让 Mac 打开应用、滚动页面、平铺窗口
- 让 AI 指导操作而不代点（Guide 模式高亮提示）
- 通过 Dry-run 预览将要执行的动作再放行
- 为其他 MCP 客户端提供窗口检查与动作执行通道

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Talk or type, and your Mac does the work. A small native macOS assistant (~9 MB) in Swift and Rust.
> L20: Blueski is a native macOS app built on AppKit/SwiftUI, ScreenCaptureKit, Apple Vision, Accessibility APIs, and a 15
> L22: It sits under your notch (or top center) as a small orb. Hold **Option + Space**, say what you want, and let go. Si

## 星数曲线

```mermaid
xychart-beta
    title "gvbytes/BlueSki 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 19 --> 44
    line [21, 22, 24, 25, 26, 27, 42]
```

2026-12-19 21 → 2026-12-26 42（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bf44865e8cdc` · [字段定义](../../DATASET.md)*
