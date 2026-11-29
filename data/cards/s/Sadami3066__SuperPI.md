# Sadami3066/SuperPI

⭐ 58 · Kotlin · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/Sadami3066/SuperPI) · 个人维护 · 中文 README

**本地优先的个人 AI Agent 生态：Android 客户端+自托管中继+插件平台**

由 Android 端个人 Agent、可选自托管 Node.js Relay 与 `.ddp` 插件平台组成的本地优先生态。Android 端基于 Jetpack Compose，可运行 Alpine/proot 内的 Linux 命令、通过无线 ADB 自动化 UI、加载签名插件；Super Mode 将一次对话转为协调器，驱动持久本地/远程 worker；Memory v3 提供分预算的结构化长期记忆与多设备同步。默认数据留在设备上，仅连接用户配置的模型提供商或自托管中继。2.0.3 未发布桌面端产物（Electron 源码重写中）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Super Mode：一个对话协调本地与远程设备 worker，流式展示进度
- Memory v3 结构化长期记忆（个人档案/关系/事件/深度索引）+多设备同步
- 10 个官方 `.ddp` 插件（飞书/企业微信/邮箱/高德/铁路等）与第三方插件模板
- 内置 Alpine/proot 环境运行 Linux 命令，支持无线 ADB/Root 屏幕自动化

## 适用场景

- 在 Android 手机上运行可执行命令和自动化操作的本地个人助理
- 多台设备间同步机器人和记忆（自托管 Relay）
- 开发签名 `.ddp` 插件扩展 Agent 能力

## 场景标签

`Agent 记忆` `AI 助手` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L25: **SuperPI** is a local-first personal AI agent ecosystem:
> L27: - **Android (`apps/android`)**: On-device personal agent built with Jetpack Compose. Long-press the power button to
> L28: - **Super Mode**: turn one conversation into a coordinator that creates and drives persistent local workers and pai

## 星数曲线

```mermaid
xychart-beta
    title "Sadami3066/SuperPI 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 55 --> 59
    line [56, 57, 58]
```

2026-11-25 56 → 2026-11-29 58（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e74202df815b` · [字段定义](../../DATASET.md)*
