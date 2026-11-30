# Gyyyn/OpenWebTTS

⭐ 79 · JavaScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/Gyyyn/OpenWebTTS) · 个人维护

**自托管 TTS 网页应用：本地朗读 PDF/EPub 文档**

开源、隐私优先的自托管文本转语音网页界面，定位为 Speechify 与 ElevenReader 的替代品。读取 PDF、EPub 及 URL 等文档并转语音，支持多 TTS 引擎（Piper、Kokoro、Coqui、Kitten、Google Cloud TTS），支持用 10 秒 wav 文件克隆声音，含自动 OCR、跳过页眉页脚、离线运行与无障碍选项。安装方式为 clone 仓库后用 venv 安装 Python 依赖并用 npm 构建，详见 BUILD.md。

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

- 支持 Piper、Kokoro、Coqui、Kitten、Google Cloud TTS 等多 TTS 引擎
- 10 秒 wav 文件进行声音克隆
- 自动 OCR 处理无文本层 PDF
- 自托管、可离线运行

## 适用场景

- 本地朗读 PDF/EPub 文档而不上传到云端
- 为阅读障碍用户配置无障碍 TTS 阅读器
- 用自己的声音克隆朗读文档

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L7: OpenWebTTS is the open-source, privacy-first alternative to Speechify and ElevenReader. Run it locally, use any TTS 
> L29: ## Supported TTS models
> L33: |**Piper**|Supported|**Recommended:** Use the integrated model downloader. **Manual:** Download a voice model from 

## 星数曲线

```mermaid
xychart-beta
    title "Gyyyn/OpenWebTTS 星数(近 9 点)"
    x-axis ["2026-10-18", "2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-25", "2026-11-26", "2026-11-30"]
    y-axis "stars" 73 --> 80
    line [74, 75, 76, 77, 74, 77, 78, 79, 79]
```

2026-10-18 74 → 2026-11-30 79（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7c549ebbdd35` · [字段定义](../../DATASET.md)*
