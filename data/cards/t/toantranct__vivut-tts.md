# toantranct/vivut-tts

⭐ 10 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/toantranct/vivut-tts) · [官网](https://vivut.org) · 个人维护

**在 CPU 上离线运行的越南语文本转语音库与服务**

ViVút 将越南语文本转成语音，提供 Python 包、JavaScript 包（含浏览器/WebAssembly）、命令行和 REST API/WebSocket 四种使用方式；模型内置于包中（Python 3.8 MB，浏览器 1.3 MB），运行时无需 GPU、API key 和网络。提供四个南北口音音色，支持数字/日期/单位等文本规范化、笑声与停顿标签、逐词时间戳与 srt/vtt 字幕、随 LLM 流式输出边生成边合成。仅支持越南语，不做歌声与声音克隆；README 含与其他 TTS 系统的对比测量及自身偏差说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型随包分发（3.8 MB），CPU 运行，无需 GPU/API key/网络
- 四种音色，支持文本规范化、笑声/叹息/停顿标签、srt/vtt 字幕与逐词时间戳
- REST API 兼容 OpenAI、Google Cloud TTS、Gemini 接口，仅需改 base_url
- 提供 MCP server，供 Claude Code、Codex、Cursor 等助手调用

## 适用场景

- 聊天机器人、语音助手和呼叫中心的语音应答
- 扬声器播报订单、付款和排队叫号
- 视频、课程和有声书的配音
- 网站和博客的"朗读"按钮，在读者设备上运行

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L22: ViVút turns Vietnamese text into speech on the CPU, from Python, JavaScript, the command line or a REST API. It is 
> L48: - The model is inside the package: 3.8 MB for Python (the download with its dependencies, ONNX Runtime, NumPy and a
> L51: - Streaming from an LLM: `tts.stream()` takes the stream of OpenAI, Gemini, Anthropic or a local model as it is, an

## 星数曲线

```mermaid
xychart-beta
    title "toantranct/vivut-tts 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 11
    line [7, 8, 9, 10, 10]
```

2026-12-26 7 → 2027-01-02 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d7b23f1ec314` · [字段定义](../../DATASET.md)*
