# HatsyRei/maid-native

⭐ 46 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/HatsyRei/maid-native) · 个人维护 · 中文 README

**连接任意 OpenAI 兼容端点的原生 Android 聊天客户端**

Kotlin/Jetpack Compose 编写的 Material 3 原生 Android 应用，APK 约 2.0 MB，无账号、无遥测。通过任意 OpenAI 兼容端点对话（OpenAI、OpenRouter 或本地 llama.cpp），支持流式 Markdown 回复、对话分支、图像/音频附件、推理折叠与 Thinking 档位、内置工具（联网搜索、URL 抓取、沙箱 JS）、远程 MCP 服务器、上下文压缩。API 密钥本机加密，历史记录本地存储并可 JSON 导入导出。提供 F-Droid、GitHub、Obtainium 安装包，也可从源码 Gradle 构建（需 JDK 21 与 Android SDK）。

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

- 连接任意 OpenAI 兼容端点，支持 LAN 扫描发现本地服务器
- 流式 Markdown 回复、对话分支与每条回复的 token/速度统计
- 内置工具（搜索、抓取 URL、沙箱 JS）与远程 MCP 服务器（Streamable HTTP）
- API 密钥本机加密，历史本地存储，支持 JSON 导入导出

## 适用场景

- 用自建或本地 llama.cpp 服务端在手机上进行私密对话
- 需要对话分支、回复预填充等进阶聊天控制的用户
- 多端点管理：保存预设并在不同模型间快速切换

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: A lightweight, Material 3 themed native Android client for OpenAI-compatible
> L30: - Streaming replies with Markdown rendering
> L49: - Works with any OpenAI-compatible endpoint

## 星数曲线

```mermaid
xychart-beta
    title "HatsyRei/maid-native 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 19 --> 48
    line [21, 22, 23, 26, 28, 29, 30, 32, 33, 34, 35, 37, 38, 40, 42, 43, 46, 46]
```

2026-11-25 21 → 2026-12-24 46（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `61f07bdb55b7` · [字段定义](../../DATASET.md)*
