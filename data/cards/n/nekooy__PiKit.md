# nekooy/PiKit

⭐ 13 · Kotlin · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/nekooy/PiKit) · 个人维护 · 中文 README

**安卓手机上的 pi 编码 Agent 客户端：开箱即用的终端 AI**

在 Android 手机上运行 pi coding agent 的原生应用。Termux 环境、Node.js 与 pi CLI 全部打包在 APK 内，首次启动时解包，无需再拉取仓库或软件包，仅需能连通模型供应商的网络。功能上提供 Work/Chat 双模式会话（Work 为完整编码 Agent，含 AGENTS.md、Web 工具与七个内置工具）、PTY 终端会话、只读文件管理器，界面用 Kotlin/Jetpack Compose 与 Miuix 实现，支持英/中/日三语。安装方式为直接下载 APK（约 110 MB），也可按文档从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- APK 内置 Termux、Node.js 与 pi CLI，首次启动解包即可用
- Work/Chat 双模式会话，Work 模式为完整编码 Agent（七个内置工具）
- PTY 终端会话与基于 $HOME 的只读文件管理器
- Jetpack Compose + Miuix 原生界面，无 WebView

## 适用场景

- 在手机上运行 pi 编码 Agent 完成代码任务
- 断网环境下用内置终端与文件管理器管理本地项目
- 给 Agent 配置 API key 或通过 pi /login 使用订阅

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: PiKit runs the pi coding agent on an Android phone. The Termux
> L27: - **Work and chat, two modes per conversation.** Work mode is the full coding agent:

## 星数曲线

```mermaid
xychart-beta
    title "nekooy/PiKit 星数(近 7 点)"
    x-axis ["2026-10-18", "2026-11-02", "2026-11-06", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 14
    line [4, 5, 4, 10, 12, 13, 13]
```

2026-10-18 4 → 2026-12-26 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a4bdd0a3397d` · [字段定义](../../DATASET.md)*
