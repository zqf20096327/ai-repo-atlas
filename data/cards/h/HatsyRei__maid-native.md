# HatsyRei/maid-native

⭐ 46 · Kotlin · MIT · 推送 2026-12-22 · [GitHub](https://github.com/HatsyRei/maid-native) · 个人维护

**直连 OpenAI 兼容接口的原生 Android 聊天客户端**

约 2 MB 的原生 Android 聊天客户端，Kotlin/Jetpack Compose 编写，直连任意 OpenAI 兼容接口。功能覆盖流式 Markdown 回复、分支对话、图片/音频附件、可折叠推理与 thinking 档位、上下文压缩、内置工具（网页搜索、URL 抓取、沙箱 JS）、远程 MCP 服务器与工具权限控制。数据本地存储、API key 设备内加密，无遥测。支持 F-Droid/GitHub/Obtainium 安装，或经 Gradle 从源码构建（需 JDK 21 与 Android SDK）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式回复、分支对话与逐条 token/速度统计
- 内置工具与远程 MCP 服务器，带 Off/Ask/Allow 权限控制
- API key 设备内加密、历史本地离线可读、JSON 导入导出
- LAN 扫描快速发现本地服务端点

## 适用场景

- 手机上接入 OpenAI/OpenRouter 或本地 llama.cpp 服务对话
- 在无遥测的本地客户端管理多端点与多模型
- 通过 MCP 与内置工具让模型读写本地文件、搜索网页

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: A lightweight, Material 3 themed native Android client for OpenAI-compatible
> L49: - Works with any OpenAI-compatible endpoint
> L67: Maid Native (`com.hatsyrei.maidnative`) is a standalone Kotlin/Compose

## 星数曲线

```mermaid
xychart-beta
    title "HatsyRei/maid-native 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 18 --> 48
    line [20, 21, 22, 23, 26, 28, 29, 30, 32, 33, 34, 35, 37, 38, 40, 42, 43, 46]
```

2026-11-24 20 → 2026-12-23 46（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c578ec61045f` · [字段定义](../../DATASET.md)*
