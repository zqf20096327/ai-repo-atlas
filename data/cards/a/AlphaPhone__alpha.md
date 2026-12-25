# AlphaPhone/alpha

⭐ 29 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/AlphaPhone/alpha) · [官网](https://alphaphone.dev) · 组织维护

**运行在手机上的开源 agentic Android 系统/启动器**

Alpha 是驻留在手机本地的个人 AI agent，通过 Ask Alpha 入口跨邮件、日历、地图、笔记、照片与文件执行操作，并在执行前请求用户确认。agent、记忆与数据库在设备端运行；推理可选 Local AI 模式，用 llama.cpp 在本机运行语言模型且不静默回退云端，登录后部分功能仍走 Alpha Cloud。普通 Android 可装 launcher APK（minSdk 29），Pixel 10a 可刷 Alpha OS 工厂镜像；开发需 Node 26、pnpm 10.24.0、Dafny 4.11 与 openssl。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 跨邮件/日历/地图/笔记/照片/文件工作，执行前请求确认
- Local AI 模式经 llama.cpp 在设备端推理，无云端静默回退
- 提供 launcher APK（Android 10+）与 Pixel 工厂镜像两种安装路径
- 内置 SHA-256 与签名证书校验流程

## 适用场景

- 在不刷机的普通 Android 手机上体验 AI agent 启动器
- 在设备端本地运行语言模型以减少云依赖
- 在 Pixel 设备上安装完整的 Alpha OS 定制系统

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8: Alpha is a personal AI agent that lives on the phone itself. Tap **Ask
> L68:  language model runs locally on the phone with `llama.cpp`, and a text turn is

## 星数曲线

```mermaid
xychart-beta
    title "AlphaPhone/alpha 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-20", "2026-12-25"]
    y-axis "stars" 25 --> 30
    line [26, 28, 29, 29]
```

2026-12-16 26 → 2026-12-25 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `2b30b1221c5d` · [字段定义](../../DATASET.md)*
