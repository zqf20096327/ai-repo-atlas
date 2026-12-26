# cschladetsch/CppComputerVoice

⭐ 3 · C++ · 推送 2026-12-04 · [GitHub](https://github.com/cschladetsch/CppComputerVoice) · 个人维护

**C++23 常驻本地语音助手：唤醒词+技能+本地 LLM**

基于 C++23 的常驻语音助手，说唤醒词（默认 Computer，可自定义）后提问或下达命令。内置三十余个本地技能（计时器、天气、日历邮件、Home Assistant、Spotify、听写等），技能未匹配时交由 LLM：默认通过 Ollama 本地运行 DeepSeek，或经 --llm anthropic 使用 Anthropic API。管线含回声消除、VAD、Silero、whisper.cpp 语音识别、Piper 本地语音合成，提供 Windows/Linux/macOS 安装脚本、Web 页面与手机访问。语音模型约 250 MB，deepseek-r1:8b 约 5 GB，需 C++23 编译器或 -Prebuilt 下载发布版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 内置技能本地即时执行，未匹配时路由到 LLM
- 默认 DeepSeek 经 Ollama 本地运行，可切换 Anthropic API
- whisper.cpp 唤醒词与语音识别 + Piper 本地语音合成，CPU 或 GPU（CUDA/Vulkan/Metal 预设）
- C ABI 插件系统支持任意语言技能，可自定义唤醒词与例程链

## 适用场景

- 在个人电脑上搭建不依赖云端的本地语音助手
- 语音控制智能家居（Home Assistant）、计时器、天气查询
- 自定义唤醒词并添加自己的技能插件与例程

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: An always-on, Alexa-style voice assistant in C++23. Say **"Computer"** (or
> L8: Over thirty built-in skills do things themselves, instantly and locally:
> L13: routines that chain them together. Everything else goes to an LLM: by
> L65: |LLM (default)|DeepSeek `deepseek-r1:8b` via Ollama, reasoning off, streamed|Local and free; same server and model 

## 星数曲线

```mermaid
xychart-beta
    title "cschladetsch/CppComputerVoice 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `ea1df93304dd` · [字段定义](../../DATASET.md)*
