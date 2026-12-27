# HatsyRei/maid-native

⭐ 47 · Kotlin · MIT · 推送 2026-12-25 · [GitHub](https://github.com/HatsyRei/maid-native) · 个人维护 · 中文 README

**直连 OpenAI 兼容端点的原生 Android 聊天客户端**

Material 3 主题的 Kotlin/Jetpack Compose 原生 Android 应用，连接任意 OpenAI 兼容 API 端点使用。支持流式 Markdown 回复、分支对话、图像/音频附件、思考预算滑块与回复预填充；内置联网搜索、URL 抓取、沙箱 JavaScript 等工具并支持远程 MCP 服务器。API 密钥在设备端加密，历史本地离线存储，可导入导出 JSON。需自行准备服务端；构建需 Android SDK 与 JDK 21。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持任意 OpenAI 兼容端点，含 LAN 扫描发现本地服务器
- 分支对话与上下文压缩（摘要后继续）
- 内置工具与远程 MCP 服务器（Streamable HTTP），工具权限可配置
- 约 2.0 MB 签名 APK，无遥测，API 密钥设备端加密

## 适用场景

- 用本地 llama.cpp 或 OpenRouter 端点在手机上对话
- 多端点多模型管理，按模型设置上下文与名称
- 需要本地存储、无遥测的隐私型聊天客户端

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: A lightweight, Material 3 themed native Android client for OpenAI-compatible
> L21: Endpoint, model, sampling, penalty, tools, MCP and thinking settings
> L48: - Remote MCP servers (Streamable HTTP)

## 星数曲线

```mermaid
xychart-beta
    title "HatsyRei/maid-native 星数(近 18 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 20 --> 49
    line [22, 23, 26, 28, 29, 30, 32, 33, 34, 35, 37, 38, 40, 42, 43, 46, 47, 47]
```

2026-11-28 22 → 2026-12-27 47（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `565e2d083d3a` · [字段定义](../../DATASET.md)*
