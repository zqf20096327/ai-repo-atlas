# zhengjim/WhisprRT

⭐ 96 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/zhengjim/WhisprRT) · 个人维护 · 中文 README

**本地离线实时语音转写与 AI 会议纪要工作台**

基于 FastAPI 的本地工作台，在浏览器中实时转写麦克风与电脑回环音频，并支持拖入本地音视频文件离线转写。语音识别在本机用 Whisper 模型推理：Apple Silicon 自动启用 MLX Metal GPU，其余平台用 faster-whisper。可对接本机 Ollama / LM Studio 或任意 OpenAI / Anthropic 兼容网关，流式生成会议纪要；记录存于本地 SQLite，支持多格式导出。录制电脑音频需配置 BlackHole / VB-CABLE 虚拟声卡；README 提示临时转写结果可能被后续上下文修正。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 麦克风与电脑音频双音源混合，基于双声道能量自动标注说话人
- 完全离线运行，本地 SQLite 归档历史并支持 TXT/Markdown/SRT/JSON 导出
- 对接 Ollama / LM Studio 或 OpenAI / Anthropic 兼容网关，SSE 流式生成纪要
- 内置 VAD、滑动窗口与片尾字幕幻觉抑制

## 适用场景

- 会议、课程、访谈中实时转写并生成 AI 纪要
- 把本地音视频文件拖入后离线批量转写导出字幕
- 隐私敏感场景下在无网环境完成语音记录与纪要

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: **本地实时语音转写与会议纪要工作台。** 在浏览器里实时记录麦克风和电脑播放的声音，也支持拖入本地音视频文件离线转写，适合会议、课程、访谈与日常语音笔记。
> L7: WhisprRT 使用 Whisper 模型在本机推理（Apple Silicon 自动启用 MLX Metal GPU，Windows / Linux / Intel Mac 使用 faster-whisper）。首次使用下载好权
> L17: - **AI 会议纪要（多协议网关 · 流式输出）**：内置「会议纪要 / 要点速览 / 口语润色」三种模板，零额外依赖对接本机 **Ollama / LM Studio** 及任意 **OpenAI（`chat/completi

## 星数曲线

```mermaid
xychart-beta
    title "zhengjim/WhisprRT 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-20", "2026-12-25"]
    y-axis "stars" 94 --> 97
    line [95, 96, 96]
```

2026-12-04 95 → 2026-12-25 96（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `88fde487ca36` · [字段定义](../../DATASET.md)*
