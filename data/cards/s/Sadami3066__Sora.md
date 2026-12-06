# Sadami3066/Sora

⭐ 71 · Kotlin · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/Sadami3066/Sora) · 个人维护 · 中文 README

**跨平台本地优先的个人 AI 助手生态（Android/桌面/中继/插件）**

本地优先、跨设备的个人 AI agent 生态，含四个组成部分：Android 原生助手（Compose UI、Alpine/proot 内运行 Linux 命令、Wireless ADB UI 自动化、加载签名 .ddp 插件）、Electron 桌面工作台（多 bot 聊天、文件/代码编辑、内置浏览器由 agent 实时控制）、Orch 多设备编排（本地与远程 worker 调度、设备间 handover）、以及自托管 Node.js 中继服务器用于配对与内存同步。数据默认留在本地硬件，仅与配置的模型端点通信。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Android 端支持 Alpine/proot 环境运行命令与 Wireless ADB UI 自动化
- Orch 模式将对话转为编排器，调度本地/远程设备 worker
- Memory v3 四预算长期记忆（SQLite/FTS5）与多设备同步
- 10 个官方 .ddp 插件及第三方 Gradle 插件模板

## 适用场景

- 在 Android 与桌面设备间同步使用个人 AI 助手
- 让 agent 控制内置浏览器完成网页操作并接管/恢复
- 自托管中继服务器实现多设备配对与数据自主
- 为飞书、企业微信、邮件等场景加载官方插件

## 场景标签

`AI 助手` `Agent 记忆` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L28: **Sora** is a local-first, cross-device personal AI agent ecosystem:
> L30: - **Android (`apps/android`)**: Native Jetpack Compose assistant (`io.github.sadami3066.sora`). Summon the fluid **
> L31: - **Desktop & Web (`apps/desktop` + `apps/web` + `apps/host`)**: Cross-platform Electron workbench powered by the l

## 星数曲线

```mermaid
xychart-beta
    title "Sadami3066/Sora 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 57 --> 72
    line [58, 60, 65, 70, 71]
```

2026-11-30 58 → 2026-12-06 71（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a89050783a31` · [字段定义](../../DATASET.md)*
