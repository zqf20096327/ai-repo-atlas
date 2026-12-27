# ayutaz/piper-plus

⭐ 255 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ayutaz/piper-plus) · [官网](https://ayutaz.github.io/piper-plus/) · 个人维护 · 中文 README

**面向嵌入式与商用场景的8语言神经 TTS 引擎与多语言语音合成**

基于 VITS 架构（MB-iSTFT-VITS2 Decoder）的神经文本转语音系统，为 rhasspy/piper 的 MIT 许可分支：自研 G2P 支持8语言（JA/EN/ZH/KO/ES/FR/PT/SV），现发布6语言的预训练模型，571说话人、内置200+术语发音词典、SSML 与音素输入、流式合成与音素时间戳输出（JSON/TSV/SRT）。提供 Python/Rust/C#/Go/C++/WASM 六种运行时、训练与微调管线、Gradio WebUI 及六类 Docker 镜像，含 Wyoming 协议镜像对接 Home Assistant。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8语言 G2P（含 OpenJTalk 日语韵律信息 A1/A2/A3），6语言预训练模型，571说话人
- 六运行时（Python/Rust/C#/Go/C++/WASM）统一支持流式合成、音素时间戳与预计算 embedding 的 voice cloning
- 推理加速支持 CUDA/CoreML/DirectML，WASM 可在浏览器内离线运行
- 附带 WavLM Discriminator、BF16 混合精度、DDP 多 GPU 训练管线

## 适用场景

- 为语音助手/嵌入式设备本地生成多语言语音
- 在浏览器中纯前端运行 TTS（无需服务器）
- 用自己的语料微调多说话人 TTS 模型
- 通过 Wyoming 镜像接入 Home Assistant 语音

## 场景标签

`语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L25: 高速・高品質なニューラルテキスト音声合成 (TTS) システム。VITS アーキテクチャを採用し、8言語のG2P/音素化と、現在6言語の学習済みモデルによるマルチスピーカー音声合成に対応。Piper のフォークで、日本語対応・音質
> L69: - **8言語G2P/音素化対応** — 日本語・英語・中国語・スペイン語・フランス語・ポルトガル語・スウェーデン語・韓国語 (ja=0, en=1, zh=2, es=3, fr=4, pt=5, sv=6, ko=7)。現行の

## 星数曲线

```mermaid
xychart-beta
    title "ayutaz/piper-plus 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-27"]
    y-axis "stars" 243 --> 256
    line [244, 245, 246, 245, 247, 248, 250, 251, 253, 254, 255, 255]
```

2026-11-28 244 → 2026-12-27 255（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b20984931c56` · [字段定义](../../DATASET.md)*
