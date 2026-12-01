# imsai-sh/fish-pocket

⭐ 476 · Swift · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/imsai-sh/fish-pocket) · [官网](https://apps.apple.com/cn/app/fish-pocket/id6830703602) · 个人维护 · 中文 README

**在 iPhone/iPad 本机运行 DeepSeek Harness 的原生 iOS 客户端**

开源 iOS App，把 DeepSeek Harness（DSH）Agent 引擎嵌进 App 在设备本机运行，界面用 SwiftUI 重写，功能对齐 DSH 官方 Web UI（对话、工具调用、审批、子智能体、插件等）。在此基础上提供 iOS 本机能力（日历/提醒/健康/照片）、经 iCTRL 操控其他 App、对话生成 Mini Apps、常驻 Bot 模式与远程管理电脑上的 Codex/Claude Code/DSH 会话。安装需 iOS 17+；也可从源码编译（macOS、Xcode、Node、xcodegen）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DSH 引擎嵌入 App 本机运行，不依赖电脑或服务器
- Node/Python/libgit2/FFmpeg 以原生代码嵌入 App，绕过 iOS 子进程限制
- 智能体可调用 iOS 系统能力（日历、提醒、健康、照片、地图等）并操控其他 App
- 远程管理电脑/服务器上的 Codex、Claude Code、DSH 会话

## 适用场景

- 在手机上直接运行智能体处理编码与日常任务
- 让智能体读写系统日历、提醒事项和健康数据
- 在手机上跟进和审批电脑上跑的 DSH/Codex 会话
- 用对话生成可放到主屏幕的小工具

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5:  在 iPhone 和 iPad 上本机运行 DSH（DeepSeek Harness），界面完全原生
> L60: - **功能对齐官方 Web UI：** 对话、工具调用、文件编辑、搜索、计划模式、审批、子智能体、智能体团队协作、定时任务和插件，DSH 官方 Web UI 能做的这里都能做。新会话选「创造模式」，还能让智能体替你写插件。
> L185: Fish Pocket 是一款开源的 iOS App，把 DeepSeek Harness（简称 DSH）的整个 Agent 引擎装进 iPhone 和 iPad，在本机运行。不用连电脑，也不用连服务器，界面用 SwiftUI 

## 星数曲线

```mermaid
xychart-beta
    title "imsai-sh/fish-pocket 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 116 --> 508
    line [148, 185, 205, 226, 245, 262, 274, 288, 321, 365, 382, 402, 413, 421, 434, 445, 448, 458, 469, 476, 476]
```

2026-11-08 148 → 2026-12-01 476（+328）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `b4f63fa70726` · [字段定义](../../DATASET.md)*
