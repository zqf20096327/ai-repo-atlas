# ayutaz/piper-plus

⭐ 254 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ayutaz/piper-plus) · [官网](https://ayutaz.github.io/piper-plus/) · 个人维护 · 中文 README

**多语言神经网络 TTS：开发者本地/嵌入生成 8 语言语音**

基于 VITS 架构的神经网络文本转语音系统，Piper 的 MIT 许可分支，内置自研 G2P 支持 8 种语言的音素化（JA/EN/ZH/KO/ES/FR/PT/SV），现发布 6 种语言的预训练模型，含 571 说话人多说话人合成、日语 OpenJTalk 韵律、自定义发音词典、流式合成与音素时间轴输出（JSON/TSV/SRT）。提供 Python/C++/C#/Rust/Go/WASM 六种运行时，并包含训练/微调功能（MB-iSTFT Decoder、BF16 混合精度、DDP 多 GPU）。提供预编译二进制文件与多语言包管理器安装方式。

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

- 6 种运行时（Python/C++/C#/Rust/Go/WASM）支持 6 语言合成，WASM 可在无服务器环境下的浏览器中运行
- MIT 许可，不依赖 espeak-ng，内置 200+ 术语的发音词典
- 训练功能：WavLM Discriminator、MB-iSTFT-VITS2 Decoder、BF16 混合精度、DDP 多 GPU 支持
- 支持语音时间轴输出（JSON/TSV/SRT）与基于 speaker_embedding 的语音克隆

## 适用场景

- 希望将本地 TTS 嵌入到机器人和嵌入式设备中
- 想要高质量生成日语语音（如 Tsukuyomi-chan 模型）
- 想要在 Home Assistant 中通过 Wyoming 协议使用语音合成
- 在单一环境下训练多说话人/多语言 TTS 模型

## 场景标签

`语音合成` `微调` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L24: 高速・高品質なニューラルテキスト音声合成 (TTS) システム。VITS アーキテクチャを採用し、8言語のG2P/音素化と、現在6言語の学習済みモデルによるマルチスピーカー音声合成に対応。Piper のフォークで、日本語対応・音質
> L68: - **8言語G2P/音素化対応** — 日本語・英語・中国語・スペイン語・フランス語・ポルトガル語・スウェーデン語・韓国語 (ja=0, en=1, zh=2, es=3, fr=4, pt=5, sv=6, ko=7)。現行の
> L94: - **PyPI** — `pip install piper-plus` で簡単インストール、8言語G2P/音素化 (現行の学習済みモデルは6言語)、**音素タイミング出力 (JSON/TSV/SRT)**、ストリーミング、HT

## 星数曲线

```mermaid
xychart-beta
    title "ayutaz/piper-plus 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 239 --> 255
    line [240, 241, 242, 244, 245, 246, 245, 247, 248, 250, 251, 253, 254]
```

2026-11-19 240 → 2026-12-18 254（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `46a8b3f0a836` · [字段定义](../../DATASET.md)*
