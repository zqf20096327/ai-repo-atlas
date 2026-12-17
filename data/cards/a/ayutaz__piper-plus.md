# ayutaz/piper-plus

⭐ 253 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ayutaz/piper-plus) · [官网](https://ayutaz.github.io/piper-plus/) · 个人维护

**多语言神经 TTS 库：为开发者在多平台生成 6 语言语音**

基于 VITS 架构的神经文本转语音系统，为开发者提供 6 种语言（JA/EN/ZH/ES/FR/PT）的预训练模型与 8 种语言的 G2P/音素化，支持多说话人（571 说话者基础模型）、流式合成、音素定时输出（JSON/TSV/SRT）、SSML 与预计算 speaker embedding 的 voice cloning。提供 Python/C++/C#/Rust/Go/WASM 六种运行时，含训练功能（多 GPU DDP、BF16 混合精度、WavLM Discriminator）。MIT 许可，不依赖 espeak-ng；预构建二进制覆盖 Windows/macOS/Linux 多架构。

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

- 6 种运行时（Python/C++/C#/Rust/Go/WASM）统一支持 6 语言合成
- OpenJTalk 韵律信息与 200+ 技术术语发音词典的日语 TTS
- 训练侧提供 MB-iSTFT Decoder、WavLM Discriminator 与多 GPU DDP
- Docker 提供 6 个镜像（推理/训练/WebUI/Wyoming 等）

## 适用场景

- 在应用中为日/中/英等 6 种语言文本生成语音
- 在浏览器内通过 WASM 运行 TTS 而无需服务器
- 在树莓派等 ARM 设备上做本地语音合成
- 用自有语料微调多说话人 TTS 模型

## 场景标签

`语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L24: 高速・高品質なニューラルテキスト音声合成 (TTS) システム。VITS アーキテクチャを採用し、8言語のG2P/音素化と、現在6言語の学習済みモデルによるマルチスピーカー音声合成に対応。Piper のフォークで、日本語対応・音質
> L94: - **PyPI** — `pip install piper-plus` で簡単インストール、8言語G2P/音素化 (現行の学習済みモデルは6言語)、**音素タイミング出力 (JSON/TSV/SRT)**、ストリーミング、HT

## 星数曲线

```mermaid
xychart-beta
    title "ayutaz/piper-plus 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 239 --> 254
    line [240, 241, 242, 244, 245, 246, 245, 247, 248, 250, 251, 253, 253]
```

2026-11-18 240 → 2026-12-17 253（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c91a368cd121` · [字段定义](../../DATASET.md)*
