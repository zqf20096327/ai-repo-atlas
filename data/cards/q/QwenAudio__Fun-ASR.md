# QwenAudio/Fun-ASR

⭐ 1,656 · C · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/QwenAudio/Fun-ASR) · [官网](https://huggingface.co/spaces/FunAudioLLM/Fun-ASR-Nano) · 组织维护 · 中文 README

**面向开发者与终端用户的语音识别模型家族与部署路径集合**

Tongyi Lab 的 Fun-ASR 语音识别模型仓库，包含 Fun-ASR-Nano（中/英/日及 7 种方言、26 种地方口音）与 31 语言的 MLT-Nano 两个 800M 参数检查点。提供多条使用路径：FunASR Python 包本地 CPU 推理、原生 Hugging Face Transformers 快速上手、llama.cpp/GGUF 无 GPU 无 Python 二进制部署、vLLM 高吞吐批量与实时流式服务（离线批量/流式 SDK/WebSocket 三种模式），并附 Windows 免 Python 字幕工具、说话人分离示例、token 时间戳与 LoRA 微调 Colab。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fun-ASR-Nano 支持中文 7 大方言与 26 种地方口音，MLT-Nano 覆盖 31 种语言
- vLLM 原生集成，提供离线批量、流式 SDK 与 WebSocket 服务三种模式
- llama.cpp/GGUF 验证包支持 Linux/macOS/Windows 无 GPU 无 Python 运行
- 原生 token 时间戳输出，可写 SRT/WebVTT/JSON 字幕文件

## 适用场景

- 把会议或视频录音离线转成字幕（SRT/WebVTT）
- 在 CPU 或边缘设备上本地转写音频而不上传数据
- 用 vLLM 部署大规模批量转写或实时字幕服务
- 识别含音乐背景的歌曲歌词或方言口音语音

## 场景标签

`语音识别` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L5: Fun-ASR is a family of speech recognition models from Tongyi Lab. Use **Nano** for Chinese (including Cantonese), En
> L87: - **Far-field High-noise Recognition:** Deeply optimized for far-distance sound pickup and high-noise scenarios (su
> L219: Fun-ASR natively integrates the vLLM engine for high-throughput batch inference and production-grade real-time str

## 星数曲线

```mermaid
xychart-beta
    title "QwenAudio/Fun-ASR 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1617 --> 1659
    line [1620, 1622, 1623, 1625, 1626, 1628, 1631, 1630, 1632, 1634, 1635, 1636, 1639, 1640, 1641, 1642, 1643, 1644, 1647, 1648, 1655, 1656, 1656]
```

2026-12-03 1,620 → 2027-01-02 1,656（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `501be00d5789` · [字段定义](../../DATASET.md)*
