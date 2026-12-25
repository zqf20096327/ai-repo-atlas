# HatsyRei/maid-native

⭐ 46 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/HatsyRei/maid-native) · 个人维护

**连接 OpenAI 兼容端点的轻量原生 Android 聊天客户端**

基于 Kotlin 与 Jetpack Compose 的 Material 3 原生 Android 应用，连接任意 OpenAI 兼容 API 端点（OpenAI、OpenRouter、本地 llama.cpp 等）。支持流式 Markdown 回复、分支对话、图像/音频/文本附件、可折叠推理输出与 thinking 档位控制、内置工具（网页搜索、URL 抓取、沙箱 JavaScript）、远程 MCP 服务器及工具权限配置。对话历史本地存储离线可读，API 密钥设备内加密，可导入导出 JSON。安装包约 2 MB，无账号无遥测，通过 F-Droid/GitHub 分发，亦可从源码构建。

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

- 支持任意 OpenAI 兼容端点，含 LAN 扫描发现本地服务器
- 分支对话、回复预填与上下文压缩等长对话管理
- 内置工具与远程 MCP 服务器（Streamable HTTP），权限可配置
- API 密钥设备内加密，历史本地存储，无遥测

## 适用场景

- 在 Android 手机上连接自己的 OpenAI 兼容服务器聊天
- 连接本地 llama.cpp 实例在局域网内使用模型
- 为对话配置工具权限与 MCP 服务器扩展能力
- 无账号、离线可读的本地聊天记录管理

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: A lightweight, Material 3 themed native Android client for OpenAI-compatible
> L49: - Works with any OpenAI-compatible endpoint

## 星数曲线

```mermaid
xychart-beta
    title "HatsyRei/maid-native 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 20 --> 48
    line [22, 23, 26, 28, 29, 30, 32, 33, 34, 35, 37, 38, 40, 42, 43, 46, 46]
```

2026-11-26 22 → 2026-12-25 46（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `286c4e97f3ff` · [字段定义](../../DATASET.md)*
