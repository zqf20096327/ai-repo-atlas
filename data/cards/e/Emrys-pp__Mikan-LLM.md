# Emrys-pp/Mikan-LLM

⭐ 3 · Kotlin · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Emrys-pp/Mikan-LLM) · 个人维护 · 中文 README

**Android 离线本地大模型聊天 App，llama.cpp 驱动**

在 Android 设备上本地运行 GGUF 模型的聊天应用：llama.cpp 以 JNI 方式静态编译进 APK，推理全程在设备端完成。应用提供对话（流式输出、Markdown、会话持久化、tok/s 统计）、模型管理（推荐模型一键下载、本地导入、HuggingFace 搜索）、语音输入（系统识别加本地 whisper.cpp 兜底）、联网搜索（Bing/SearXNG 抓取作参考资料），并对外暴露局域网 OpenAI 兼容 API 与内嵌网页聊天界面。仅支持 arm64-v8a 单文件 GGUF，GPU 加速适配中，API 为单并发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp 静态编译进 APK，GGUF 模型全程离线运行
- 局域网 OpenAI 兼容 API（/v1/chat/completions 等，SSE 流式）与内嵌网页聊天页
- 三种模型导入：内置推荐下载、本地 GGUF 导入、HuggingFace 在线搜索
- 语音输入三档引擎：系统识别联网优先，断网自动切本地 whisper.cpp

## 适用场景

- 平板或手机上不联网使用本地大模型对话
- 给同一局域网内的其他应用提供 OpenAI 兼容本地接口
- 导入自己下载的任意单文件 GGUF 微调模型
- 断网环境下用 whisper 做语音输入转文字

## 场景标签

`聊天机器人` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L9: 在 Android 设备上离线跑 GGUF 大模型：应用内对话 + 局域网 OpenAI 兼容 API + 浏览器网页对话。
> L29: |对话|流式输出、Markdown 渲染（代码块可复制）、停止生成、重新生成、会话持久化；每条回答显示模型图标（按名称自动匹配）、模型名、平均 tok/s 与生成中的实时 tok/s|
> L30: |局域网 API|OpenAI 兼容：`/v1/chat/completions`（含 SSE 流式）、`/v1/completions`、`/v1/models`、`/health`|

## 星数曲线

```mermaid
xychart-beta
    title "Emrys-pp/Mikan-LLM 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3c8a6e11ee70` · [字段定义](../../DATASET.md)*
