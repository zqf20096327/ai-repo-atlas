# PStarH/LLM-boost-recognition

⭐ 63 · Python · GPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/PStarH/LLM-boost-recognition) · 个人维护

**本地 OCR 与语音转写文本清洗工具链，含可选后端**

一个可运行的 OCR 与语音转写（ASR）文本清洗管线：确定性核心只做文本规范化、分块与纠错回退，不依赖 OCR/ASR/LLM，安装轻量并有 CI 测试。OCR 调用 Tesseract 命令行（PDF 需 pdf2image+Poppler），语音转写用 faster-whisper（首次运行下载模型，CPU 可用），LLM 纠错通过本地 Ollama 服务完成，失败时回退到确定性清洗结果。提供 llm-boost 命令行与 demo 子命令，GPL-3.0-only 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性核心无 OCR/ASR/LLM 依赖，可选后端按需安装
- LLM 纠错失败或输出异常时自动回退确定性清洗
- Tesseract 缺失时自动跳过，错误信息附带安装命令
- 覆盖规范化、分块、回退行为的 pytest 测试套件与 GitHub Actions CI

## 适用场景

- 把扫描件图片或 PDF 批量转成清洗后的文本
- 将录音文件转写为文字并做规范化处理
- 用本地 Ollama 模型对 OCR/转写结果做文本纠错

## 场景标签

`OCR` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: A small, runnable OCR and speech-to-text cleanup pipeline. The deterministic
> L76: python -m llm_boost voice path/to/audio.wav --model base
> L91: python -m llm_boost ocr image.png --llm

## 星数曲线

```mermaid
xychart-beta
    title "PStarH/LLM-boost-recognition 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-06"]
    y-axis "stars" 62 --> 64
    line [63, 63]
```

2026-12-02 63 → 2026-12-06 63（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `28f09fd665c4` · [字段定义](../../DATASET.md)*
