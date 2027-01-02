# xybrid-ai/xybrid

⭐ 556 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/xybrid-ai/xybrid) · [官网](https://xybrid.ai) · 组织维护

**为应用/游戏开发者提供端侧运行 LLM、语音识别与语音合成的多平台 SDK**

Xybrid 是跨平台端侧 AI 工具包，核心是通过统一的模型注册表与运行接口，在 iOS、Android、macOS、Linux、Windows 上以离线方式加载并运行语言模型、语音转文字与文字转语音模型。提供 Flutter、Swift、Kotlin、React Native、Unity、Rust、Python、Web SDK 与 CLI 共 9 种接入形态；支持用 YAML 定义多模型推理管线（MMP，实验性）；模型可来自内置注册表、Hugging Face GGUF 或本地文件，BYM 支持为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 9 种 SDK/CLI 接入形态，覆盖 Flutter/Swift/Kotlin/React Native/Unity/Rust/Python/Web
- YAML 定义多模型推理管线（MMP），可按阶段读取中间输出
- 支持注册表模型、Hugging Face GGUF、本地 GGUF/ONNX/SafeTensors 三类加载路径
- LLM、ASR（Whisper 等）、TTS（Kokoro/Phonon 等）统一加载接口

## 适用场景

- 在移动应用中离线运行本地 LLM 或语音模型
- 游戏内集成端侧推理（Unity SDK）
- 用 YAML 串联 ASR→LLM→TTS 构建语音助手
- 加载自己的 GGUF/ONNX 模型做端侧部署

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L7:  Run LLMs, ASR, and TTS natively in apps and games.
> L37: Install and run a model in your language of choice.
> L50: Each badge links to its platform setup. See the full

## 星数曲线

```mermaid
xychart-beta
    title "xybrid-ai/xybrid 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 532 --> 558
    line [534, 535, 536, 537, 536, 538, 540, 541, 543, 544, 551, 556, 556]
```

2026-12-04 534 → 2027-01-02 556（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5e3851e10b25` · [字段定义](../../DATASET.md)*
