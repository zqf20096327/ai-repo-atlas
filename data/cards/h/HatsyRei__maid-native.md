# HatsyRei/maid-native

⭐ 42 · Kotlin · MIT · 推送 2026-12-18 · [GitHub](https://github.com/HatsyRei/maid-native) · 个人维护 · 中文 README

**直连 OpenAI 兼容端点的轻量原生 Android 聊天客户端**

Material 3 主题的 Kotlin/Jetpack Compose 原生 Android 客户端，APK 约 2.0 MB，无账号、无遥测、无广告。支持流式 Markdown 回复、会话分支与重生成、图片/音频/文本附件、可折叠推理输出、上下文压缩与用量统计；内置日期、骰子、抓取 URL、网络搜索（自备引擎如 SearXNG）与沙箱 JavaScript 等工具，支持远程 MCP 服务器与工具权限控制。API 密钥设备内加密，历史本地存储并可 JSON 导入导出，界面提供英文与简体中文。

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

- 兼容任意 OpenAI-compatible 端点，含局域网扫描发现本地服务器
- 会话分支、消息重生成与上下文压缩（摘要续聊）
- 内置工具（日期/骰子/URL 抓取/网络搜索/沙箱 JS）与远程 MCP 支持
- API 密钥设备内加密、历史本地离线可读、JSON 导入导出

## 适用场景

- 在手机上连接自建 llama.cpp 本地服务器聊天
- 用 OpenRouter 等 OpenAI 兼容服务进行多模态对话
- 无遥测环境下离线查阅历史对话并备份导出

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: A lightweight, Material 3 themed native Android client for OpenAI-compatible
> L49: - Works with any OpenAI-compatible endpoint
> L30: - Streaming replies with Markdown rendering

## 星数曲线

```mermaid
xychart-beta
    title "HatsyRei/maid-native 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 17 --> 44
    line [19, 20, 21, 22, 23, 26, 28, 29, 30, 32, 33, 34, 35, 37, 38, 40, 42, 42]
```

2026-11-22 19 → 2026-12-21 42（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `54fb715c1d70` · [字段定义](../../DATASET.md)*
