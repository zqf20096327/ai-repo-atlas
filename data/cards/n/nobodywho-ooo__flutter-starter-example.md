# nobodywho-ooo/flutter-starter-example

⭐ 21 · Dart · EUPL-1.2 · 推送 2026-12-17 · [GitHub](https://github.com/nobodywho-ooo/flutter-starter-example) · [官网](https://github.com/nobodywho-ooo/nobodywho) · 组织维护

**Flutter 示例应用：演示 NobodyWho 在设备端本地运行 LLM**

NobodyWho 库的 Flutter 入门示例应用，演示在移动设备上本地运行 LLM 的能力：本地模型流式聊天、工具调用（自定义函数）、多模态图像/音频输入、嵌入模型与 cross-encoder 重排的语义搜索（RAG）、语音转文本（Whisper）与文本转语音（Kokoro/Pocket TTS/Supertonic 3）、以及预定义答案评分。提供模型下载脚本与 hf:// URL 直接加载（本地缓存），说明模型选择、内存要求与最低设备规格。已在 iOS、Android、macOS 上测试，不支持 Flutter Web。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | EUPL-1.2 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM 流式聊天与工具调用（模型需支持 function calling）
- 多模态图像/音频输入与嵌入+重排的 RAG 语义搜索
- STT（Whisper）与 TTS（Kokoro、Pocket TTS、Supertonic 3）
- hf:// URL 模型加载与本地缓存，或脚本下载至 assets

## 适用场景

- 学习如何在 Flutter 应用中集成本地 LLM 推理
- 为移动端聊天/语音/多模态功能搭建起步项目
- 在旧款或旗舰手机上测试设备端模型推理表现

## 场景标签

`语音合成` `语音识别` `RAG` `多模态` · 领域:内容生成

## 证据(README 行号)

> L9: This starter app demonstrates the capabilities of **NobodyWho**, a library designed to run LLMs locally and efficien
> L13: - **Chat** — stream responses from a local LLM
> L21: The app has been tested on **iOS, Android, and macOS**, and should also work on **Linux and Windows**. Flutter Web 

## 星数曲线

```mermaid
xychart-beta
    title "nobodywho-ooo/flutter-starter-example 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-22 20 → 2026-12-21 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `82c0f0e2388c` · [字段定义](../../DATASET.md)*
