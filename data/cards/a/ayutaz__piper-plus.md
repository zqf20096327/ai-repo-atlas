# ayutaz/piper-plus

⭐ 255 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ayutaz/piper-plus) · [官网](https://ayutaz.github.io/piper-plus/) · 个人维护 · 中文 README

**面向开发者的多语言神经网络 TTS，生成文本转语音**

基于 VITS 架构的神经文本转语音系统，Piper 的 fork。代码支持 8 语言 G2P/音素化（JA/EN/ZH/ES/FR/PT/SV/KO），现发布 6 语言训练模型；日语集成 OpenJTalk 与韵律信息（A1/A2/A3）。提供 Python/C++/C#/Rust/Go/WASM 六种运行时，支持流式合成、音素时间戳输出（JSON/TSV/SRT）、SSML、预计算 speaker embedding 的 voice cloning。预训练模型包含 571 说话人基础模型与 tsukuyomi 等单语模型，含训练功能（WavLM Discriminator、MB-iSTFT Decoder、多 GPU DDP）。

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

- 6 运行时（Python/C++/C#/Rust/Go/WASM）覆盖，C API 支持 FFI
- 8 语言 G2P，现成 6 语言模型，内置 200+ 技术术语发音字典
- 音素时间戳输出与流式合成；WebAssembly 可在浏览器内运行
- 训练侧支持 WavLM Discriminator、BF16 mixed precision、DDP 多 GPU

## 适用场景

- 为应用嵌入离线文本转语音能力（含移动端与浏览器）
- 为日语等语言微调定制 TTS 模型
- 通过 C API 将合成集成到 Flutter/Godot/Swift 应用
- 在树莓派等 ARM 设备上本地运行语音合成

## 场景标签

`语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L25: 高速・高品質なニューラルテキスト音声合成 (TTS) システム。VITS アーキテクチャを採用し、8言語のG2P/音素化と、現在6言語の学習済みモデルによるマルチスピーカー音声合成に対応。Piper のフォークで、日本語対応・音質
> L105: 6 ランタイム (Python/Rust/C#/Go/JS-WASM/C++) で現行学習済みモデルの6言語合成を実現し、8言語のG2P/音素化も提供します。音素タイミング・ストリーミング (文単位分割含む)・モデル互換の事前計
> L69: - **8言語G2P/音素化対応** — 日本語・英語・中国語・スペイン語・フランス語・ポルトガル語・スウェーデン語・韓国語 (ja=0, en=1, zh=2, es=3, fr=4, pt=5, sv=6, ko=7)。現行の

## 星数曲线

```mermaid
xychart-beta
    title "ayutaz/piper-plus 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-26"]
    y-axis "stars" 243 --> 256
    line [244, 245, 246, 245, 247, 248, 250, 251, 253, 254, 255]
```

2026-11-27 244 → 2026-12-26 255（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fed96f579886` · [字段定义](../../DATASET.md)*
