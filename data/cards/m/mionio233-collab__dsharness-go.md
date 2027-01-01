# mionio233-collab/dsharness-go

⭐ 33 · C++ · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/mionio233-collab/dsharness-go) · [官网](https://dsharnessgo.top/) · 个人维护 · 中文 README

**DeepSeek Harness 移动端客户端：手机本地/远程运行 AI 并控制手机**

Android（Kotlin + Jetpack Compose）与 iOS（Swift 6 + SwiftUI）原生客户端，提供两种使用方式：连接电脑端 DeepSeek Harness（局域网扫码或同账号加密中继，支持工具审批、任务查看），或手机独立使用。独立模式下内置 llama.cpp 运行 GGUF 大语言/视觉模型、stable-diffusion.cpp 本机文生图，也可配置 DeepSeek/OpenAI/Anthropic 兼容 API。手机操控基于 Android 无障碍服务，含敏感界面拦截脱敏与本地加密存储；AGPL-3.0 协议，Android 提供 Releases 签名 APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 llama.cpp（GGUF 端侧语言与视觉模型）与 stable-diffusion.cpp 本机文生图
- 连接电脑端 DeepSeek Harness：扫码配对或同账号加密中继，远程审批与任务管理
- 基于 Android 无障碍服务的三态悬浮控制岛，敏感操作强制交还本人
- 插件广场（schema v2），支持桌宠、主题与自定义 SKILL.md 技能

## 适用场景

- 在手机上离线运行 GGUF 模型，随时使用 AI 助手
- 离开电脑后通过手机继续查看和审批桌面端的 AI 任务
- 让 AI 在手机上代替执行开屏跳过、定时任务等自动化操作

## 场景标签

`AI 助手` `图像生成` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L68: |模型来源|电脑端全部模型、工具与项目上下文|手机端多 API 供应商 / 离线 GGUF / 本机生图|
> L77: - **本地模型与本机生图**：内置 **llama.cpp**（GGUF 端侧大语言 & 视觉模型）与 **stable-diffusion.cpp**（本机离线文生图），支持模型下载、导入与存储管理，无需安装 Linux 模拟
> L85: - **手机独立使用**：进入「设置 → 手机端 API 服务」配置 DeepSeek / OpenAI / Anthropic 兼容供应商，或进入「设置 → 本地模型」下载离线 GGUF 模型；

## 星数曲线

```mermaid
xychart-beta
    title "mionio233-collab/dsharness-go 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 34
    line [20, 21, 22, 23, 24, 25, 26, 28, 29, 30, 31, 32, 33, 33]
```

2026-12-03 20 → 2027-01-01 33（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `255d0ad46b0b` · [字段定义](../../DATASET.md)*
