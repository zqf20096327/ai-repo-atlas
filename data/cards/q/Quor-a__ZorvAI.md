# Quor-a/ZorvAI

⭐ 127 · Kotlin · NOASSERTION · 推送 2026-11-22 · [GitHub](https://github.com/Quor-a/ZorvAI) · [官网](https://github.com/Quor-a/ZorvAI/releases) · 个人维护 · 中文 README

**安卓端开源设备端 AI Agent 助手：离线推理+手机操控**

运行于 Android 8.0+ 的设备端 AI Agent 应用：将推理与执行放在手机本地，内置 235 个工具（读屏/点按、文件、终端、定时、知识库等），L1–L5 分级特权执行并要求逐级授权；内置 MNN / llama.cpp 离线推理引擎、本地 STT/TTS、proot Ubuntu 24.04 沙箱、MCP 客户端、APK 级插件框架（14 种扩展点），并通过飞书/QQ/微信通道在线。Kotlin + Jetpack Compose 编写，源码构建需 JDK 17+、Android SDK 与 NDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 235 个内置工具 + Tool-first 注册表机制，L1–L5 特权分级授权
- MNN / llama.cpp 离线推理引擎编译进 APK，配本地 STT/TTS 与 RAG
- proot Ubuntu 24.04 沙箱（约 64MB rootfs 随包内置）与终端模拟器
- APK 级插件框架提供 14 种扩展点，ACI 协议让任意 App 暴露为可调用能力

## 适用场景

- 在手机上离线运行 AI Agent 完成设备操控任务
- 通过飞书/QQ/微信接入自己的 AI 机器人
- 开发 APK 插件为 Agent 添加新工具与界面

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L56: > Zorv AI 把「对话助手」做成一个真正能操作手机的 Agent：它在设备上运行，能用无障碍 / Shizuku / ROOT 等通道操控系统，调用 **235 个内置工具**，运行 **MNN / llama.cpp 离线
> L72: 1. **让 AI 能动手**。内置 235 个工具，覆盖读屏/点按、文件、通信、定时、终端、知识库等；更高权限的能力（Shizuku、设备管理员、ROOT、应用内 Linux）按 **L1–L5** 分级，**每一级都要你显式授
> L99: |**离线 LLM 引擎**|内置 **MNN / llama.cpp** 本地推理（`QuroLocalEngineNative`），支持流式、`<think>` 思考段流式上屏、本地工具调用、会话常驻复用|

## 星数曲线

```mermaid
xychart-beta
    title "Quor-a/ZorvAI 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 109 --> 128
    line [110, 111, 113, 115, 116, 117, 119, 120, 121, 123, 122, 123, 124, 126, 127, 127]
```

2026-11-26 110 → 2026-12-25 127（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `c14e41dcd2cf` · [字段定义](../../DATASET.md)*
