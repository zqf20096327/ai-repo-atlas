# nekooy/PiKit

⭐ 13 · Kotlin · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/nekooy/PiKit) · 个人维护 · 中文 README

**在安卓手机上运行 pi 编码 Agent 的原生应用**

PiKit 将 pi 编码 Agent 打包进安卓 APK：Termux 环境、Node.js 与 pi CLI 随 APK 内置并在首次启动时解包，无需额外下载依赖，只需能连通模型提供商的 API。界面用 Kotlin 与 Jetpack Compose（Miuix 组件库）实现，无 WebView，支持中英日三语；对话基于 pi 的 RPC 协议，提供 Work/Chat 双模式、PTY 终端与工作区文件管理器，可在设置页填 API key 或用 pi /login 订阅登录。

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

- Termux 环境、Node.js 与 pi CLI 内置于 APK，首次启动解包即可用
- Work 模式为完整编码 Agent（7 个内置工具、AGENTS.md、Web 工具），Chat 模式仅预设上下文
- 内置 PTY 终端与只读文件管理器，支持后台保持会话
- 模型与 thinking level 切换无需重启 Agent，显示上下文窗口占用环

## 适用场景

- 在手机上运行 pi 编码 Agent 处理编码任务
- 移动端通过对话与 Agent 交互并查看终端、文件
- 平板上以订阅或 API key 方式接入模型服务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A clean Android AI agent built on pi and Termux.
> L9: PiKit runs the pi coding agent on an Android phone. The Termux
> L27: - **Work and chat, two modes per conversation.** Work mode is the full coding agent:

## 星数曲线

```mermaid
xychart-beta
    title "nekooy/PiKit 星数(近 7 点)"
    x-axis ["2026-10-18", "2026-11-02", "2026-11-06", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-31"]
    y-axis "stars" 3 --> 14
    line [4, 5, 4, 10, 12, 13, 13]
```

2026-10-18 4 → 2026-12-31 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b43f58b1e249` · [字段定义](../../DATASET.md)*
