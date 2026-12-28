# HatsyRei/maid-native

⭐ 47 · Kotlin · MIT · 推送 2026-12-27 · [GitHub](https://github.com/HatsyRei/maid-native) · 个人维护 · 中文 README

**直连 OpenAI 兼容端点的轻量原生 Android 聊天客户端**

约 2 MB 的 Kotlin/Jetpack Compose 原生 Android 客户端，连接任意 OpenAI 兼容 API 端点。支持流式 Markdown 回复、分支对话、图像/音频附件、思维链滑块、回复预填充、上下文压缩摘要、内置工具（网页搜索/沙箱 JS/文件读写）、远程 MCP 服务器，以及按端点扫描局域网本地服务器。API 密钥在设备端加密，历史本地存储，可 JSON 导入导出。无账号、无遥测、无广告。是 Mobile-Artificial-Intelligence/maid 的原生重实现，需 Android SDK 与 JDK 21 从源码构建。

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

- 支持任意 OpenAI 兼容端点与局域网本地服务器扫描
- 分支对话、上下文压缩与逐回复 token/速度统计
- 内置工具（网页搜索/URL 抓取/沙箱 JS）与远程 MCP 服务器
- API 密钥设备端加密、历史本地离线可读，APK 约 2 MB

## 适用场景

- 用自有 API key 或本地 llama.cpp 服务器在手机上聊天
- 不联网上传数据、要求对话历史仅存本地的场景
- 通过 MCP 与内置工具让模型执行网页搜索和文件操作

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: A lightweight, Material 3 themed native Android client for OpenAI-compatible
> L52: - Works with any OpenAI-compatible endpoint
> L71: Maid Native (`com.hatsyrei.maidnative`) is a standalone Kotlin/Compose

## 星数曲线

```mermaid
xychart-beta
    title "HatsyRei/maid-native 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-28"]
    y-axis "stars" 20 --> 49
    line [22, 23, 26, 28, 29, 30, 32, 33, 34, 35, 37, 38, 40, 42, 43, 46, 47, 47]
```

2026-11-29 22 → 2026-12-28 47（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6d7da746d7b0` · [字段定义](../../DATASET.md)*
