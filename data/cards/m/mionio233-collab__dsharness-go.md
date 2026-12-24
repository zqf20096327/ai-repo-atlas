# mionio233-collab/dsharness-go

⭐ 28 · Kotlin · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/mionio233-collab/dsharness-go) · [官网](https://dsharnessgo.top/) · 个人维护 · 中文 README

**DeepSeek Harness 第三方安卓客户端：本地/云端模型加手机自动化代操**

基于 Kotlin + Jetpack Compose 的原生 Android 客户端，APK 约 25 MB。可在手机端配置 API 供应商或内置 llama.cpp 运行离线 GGUF 大语言与视觉模型、stable-diffusion.cpp 本机文生图；提供三态悬浮控制岛的手机自动化操控（无障碍服务、Android 11+ 免录屏弹窗截屏），敏感界面强制拦截脱敏。可选安装 dsh-go-workspace 插件与电脑端 DeepSeek Harness 局域网或中继互联，实现任务审批与流式同步。iOS 版开发中，代码采用 AGPL-3.0。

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

- 内置 llama.cpp（GGUF 端侧大语言与视觉模型）与 stable-diffusion.cpp（离线文生图）
- 手机操控 2.0：三态悬浮控制岛、免录屏弹窗原生截屏、敏感界面强制脱敏
- 配合 dsh-go-workspace 插件与电脑端互联，支持任务审批与工具调用交互
- 内置交付查看器：HTML/图片/视频/代码/CSV 等 App 内直接预览与液态玻璃分享卡

## 适用场景

- 在手机上离线运行 GGUF 模型随身使用 AI
- 配置 API 供应商在移动端与模型对话并查看交付内容
- 让 AI 代为操作手机完成定时自动化任务
- 离开电脑时继续查看和审批桌面端 Harness 的任务

## 场景标签

`图像生成` `推理引擎` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19:  原生 Kotlin + Jetpack Compose 构建，单包约 25 MB，内置端侧推理与生图引擎，支持应用内一键更新。
> L72: - **本地模型与本机生图**：内置 **llama.cpp**（GGUF 端侧大语言 & 视觉模型）与 **stable-diffusion.cpp**（本机离线文生图），支持模型下载、导入与存储管理，无需安装 Linux 模拟
> L80: - **手机独立使用**：进入「设置 → 手机端 API 服务」配置 DeepSeek / OpenAI / Anthropic 兼容供应商，或进入「设置 → 本地模型」下载离线 GGUF 模型；

## 星数曲线

```mermaid
xychart-beta
    title "mionio233-collab/dsharness-go 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 16 --> 29
    line [17, 18, 19, 18, 20, 21, 22, 23, 24, 25, 26, 28]
```

2026-11-25 17 → 2026-12-24 28（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0547b0fc627a` · [字段定义](../../DATASET.md)*
