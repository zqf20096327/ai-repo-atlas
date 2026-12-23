# Andrea-Difino/WaveRedact

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Andrea-Difino/WaveRedact) · [官网](https://andrea-difino.github.io/WaveRedact/) · 个人维护

**本地运行的音频转录与 PII 消隐流水线，数据不出机器**

面向需要在本地处理含敏感信息音频的用户：用 faster-whisper 转录本地音频，用 GLiNER 模型检测 PII，再以静音或提示音替换命中片段并输出 _censored 文件；可选接入 llama.cpp 运行本地 LLM（按内存自动选择 Qwen2.5-7B 或 Gemma-3-4b）提升检测精度。提供 CLI，支持三档脱敏级别、自定义标签 JSON、mp3/wav/flac/m4a/ogg 格式；LLM 服务器启动失败时自动降级继续。要求 ffmpeg 在 PATH 中，模型首次运行自动下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- faster-whisper 转录 + GLiNER PII 检测 + 静音/提示音替换的完整流水线
- 100% 本地执行，数据不离开机器
- 可选 llama.cpp 运行本地 LLM 验证，按系统 RAM 自动切换模型
- base/medium/total 三档脱敏级别与自定义标签支持

## 适用场景

- 发布播客或录音前清除其中的密码、卡号等敏感信息
- 在离线/隐私受限环境中转录并脱敏访谈录音
- 批量处理文件夹中的音频并自动输出脱敏副本

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L1: An advanced architecture for the anonymization and protection of sensitive data (PII) in transcriptions.
> L3:  WaveRedact leverages a hybrid pipeline combining compact NER models (GLiNER) with strictly local Large Language Mod
> L11: - Transcribes local audio with Whisper.

## 星数曲线

```mermaid
xychart-beta
    title "Andrea-Difino/WaveRedact 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `90dffd188239` · [字段定义](../../DATASET.md)*
