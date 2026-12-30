# nobodywho-ooo/react-native-starter-example

⭐ 13 · TypeScript · EUPL-1.2 · 推送 2026-12-14 · [GitHub](https://github.com/nobodywho-ooo/react-native-starter-example) · [官网](https://github.com/nobodywho-ooo/nobodywho) · 组织维护

**在手机本地运行 LLM 的 React Native 库示例应用**

NobodyWho 的 React Native starter 示例应用，演示该库在移动设备上本地运行模型的能力：本地 LLM 流式对话、工具调用、多模态图像/音频输入、嵌入与 RAG 语义搜索、STT 语音转写、TTS 语音合成以及 Laya 决策模型分类。提供 npm 安装依赖、脚本预下载模型（Hugging Face .gguf）或运行时 hf:// URL 加载两种模型获取路径，支持 Android/iOS 运行。内存要求：设备可用 RAM 至少为模型文件的两倍。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | EUPL-1.2 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM 流式对话与自定义函数工具调用
- 图像与音频多模态输入、嵌入模型与重排器语义搜索
- STT 支持 Whisper，TTS 支持 Kokoro/Pocket TTS/Supertonic 3
- hf:// URL 直接从 Hugging Face 加载并本地缓存模型

## 适用场景

- 在 Android/iOS 应用中集成离线本地 LLM 功能
- 给移动应用添加语音转写与语音合成能力
- 在设备端实现基于嵌入模型的语义搜索/RAG

## 场景标签

`语音合成` `语音识别` `RAG` · 领域:内容生成

## 证据(README 行号)

> L10: This starter app demonstrates the capabilities of **NobodyWho**, a library designed to run LLMs locally and efficie
> L14: - **Chat** — stream responses from a local LLM
> L24: First, you will need to run `npm install` to install dependencies.

## 星数曲线

```mermaid
xychart-beta
    title "nobodywho-ooo/react-native-starter-example 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8d88473e6b68` · [字段定义](../../DATASET.md)*
