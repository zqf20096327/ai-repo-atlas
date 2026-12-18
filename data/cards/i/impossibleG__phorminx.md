# impossibleG/phorminx

⭐ 116 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/impossibleG/phorminx) · [官网](phorminx.net) · 个人维护

**Windows 本地优先的听写与会议转录、笔记应用**

面向 Windows 10/11 的本地优先语音应用：Ctrl+Alt+Space 即时听写，Vosk 快速模式与 Whisper 精确模式（可选 Vulkan GPU）本地识别，可选本地 Ollama 模型做多轮格式化、词库纠错与按应用的 profile 配置。会议功能同时采集麦克风与电脑音频转录并本地翻译；另有 Investigations 卡片研究（本地 OCR、带引用的助手回答）、语义搜索、Actions HTTP 发送，以及经 Tor 的点对点消息。识别、格式化、OCR 均在本机运行，音频仅保留在内存。提供 Windows 安装包与源码构建，MIT 许可，当前为 alpha 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地语音识别：Vosk 即时模式与 Whisper 精确模式（可选 Vulkan GPU）
- 本地 Ollama 模型多轮格式化、词库纠错与会议行级翻译
- Investigations 整合文本、截图 OCR、链接与语音笔记为卡片，助手回答带卡片引用
- 经 Tor 嵌入 Arti 客户端的点对点消息，无中心服务器，默认关闭

## 适用场景

- 在任意应用中按快捷键口述并由本地模型整理文本
- 会议中同时转录双方语音并生成翻译
- 围绕一个问题收集资料、截图与语音笔记并导出 Markdown
- 不依赖付费 AI 服务地保持语音与笔记的本地存储

## 场景标签

`语音识别` `知识库管理` `语义搜索` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L7:  Local-first dictation, meetings and research notes for Windows.
> L36: Dictation: press Ctrl+Alt+Space, speak, the speech is recognized locally, optionally formatted by a local Ollama mo
> L174:  individual steps. Ollama is optional; dictation works without AI formatting.

## 星数曲线

```mermaid
xychart-beta
    title "impossibleG/phorminx 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-18"]
    y-axis "stars" 113 --> 127
    line [126, 118, 116, 115, 114, 115, 116, 116]
```

2026-11-19 126 → 2026-12-18 116（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `97b29a4d24d2` · [字段定义](../../DATASET.md)*
