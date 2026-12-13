# Gyyyn/OpenWebTTS

⭐ 82 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Gyyyn/OpenWebTTS) · 个人维护

**自托管的本地 TTS 文档朗读 Web UI，替代 Speechify**

开源自托管文本转语音 Web 应用：导入 PDF、EPUB、URL 等文档并朗读，强调隐私与离线使用，无订阅与追踪。支持多 TTS 引擎（Piper、Kokoro、Coqui、Kitten、Google Cloud TTS、Phonon），含 10 秒 wav 样本的语音克隆、无文本 PDF 的自动 OCR、自动跳过页眉页脚，并提供无障碍选项。通过 clone 仓库、Python venv 加 npm 构建运行，详见 BUILD.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Piper/Kokoro/Coqui/Kitten 等多 TTS 引擎，含集成模型下载器
- 10 秒 wav 文件语音克隆（Coqui）
- 自动 OCR 处理无文本 PDF，支持 URL 导入
- 自托管、离线优先、无订阅

## 适用场景

- 本地朗读 PDF 和 EPUB 文档
- 为阅读障碍（dyslexia/ADHD）用户提供无障碍朗读
- 克隆指定音色来朗读文档
- 离线环境下处理文档转语音

## 场景标签

`语音合成` `文档解析` · 领域:内容生成

## 证据(README 行号)

> L7: OpenWebTTS is the open-source, privacy-first alternative to Speechify and ElevenReader. Run it locally, use any TTS 
> L31: |Model|Status|Setup|

## 星数曲线

```mermaid
xychart-beta
    title "Gyyyn/OpenWebTTS 星数(近 11 点)"
    x-axis ["2026-10-26", "2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-25", "2026-11-26", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 73 --> 83
    line [74, 75, 76, 77, 74, 77, 78, 79, 81, 82, 82]
```

2026-10-26 74 → 2026-12-13 82（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `237d8def64ba` · [字段定义](../../DATASET.md)*
