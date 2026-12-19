# HatsyRei/maid-native

⭐ 42 · Kotlin · MIT · 推送 2026-12-18 · [GitHub](https://github.com/HatsyRei/maid-native) · 个人维护 · 中文 README

**原生 Android 端的 OpenAI 兼容接口聊天客户端（约 2 MB APK）**

以 Kotlin/Jetpack Compose 编写的原生 Android 聊天客户端，连接任意 OpenAI 兼容端点（OpenAI、OpenRouter 或本地 llama.cpp 服务器）。支持流式 Markdown 输出、可分支的对话树、图片/音频/文本附件、机内工具调用（时间、骰子、抓取网页、自配搜索引擎、JS 沙箱）、远程 MCP 服务器接入、系统提示词与采样参数控制；API 密钥经 AndroidKeyStore 加密、无遥测，历史记录存 Room 可离线浏览。提供 F-Droid 下载；从源码构建需 Android SDK 与 JDK 21。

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

- 流式 Markdown 聊天与可编辑/再生的分支对话树
- 机内工具调用（日期、骰子、Fetch URL、Web search、JS 沙箱）与远程 MCP 服务器接入
- API 密钥 AndroidKeyStore AES/GCM 加密，无账号/遥测/广告，离线可读历史
- 子网扫描发现本地 llama.cpp 兼容服务器；含统计脚注与采样/惩罚参数控制

## 适用场景

- 在 Android 手机上连接自建或云端 OpenAI 兼容端点聊天
- 接入本地 llama.cpp 服务器实现局域网内私有对话
- 为模型配置机内工具与 MCP 服务器完成查网页、跑代码等任务
- 导入导出对话并以系统提示词与采样参数定制模型行为

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: A lightweight, Material 3 themed native Android client for OpenAI-compatible
> L79: - **MCP servers** — the **MCP** chip beside Tools adds remote [Model Context

## 星数曲线

```mermaid
xychart-beta
    title "HatsyRei/maid-native 星数(近 18 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 17 --> 44
    line [19, 20, 21, 22, 23, 26, 28, 29, 30, 32, 33, 34, 35, 37, 38, 40, 42, 42]
```

2026-11-20 19 → 2026-12-19 42（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cb613ea9e8f0` · [字段定义](../../DATASET.md)*
