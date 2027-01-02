# zamin-naqvi/mote

⭐ 11 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zamin-naqvi/mote) · 个人维护

**Windows/Linux 离线本地 AI 应用：聊天、语音、图像全在本机**

Mote 是在 Windows 10/11 与 Linux x64 上全离线运行的桌面应用，单安装包约 100 MB，内置全部运行时。功能覆盖本地 LLM 聊天（Markdown/KaTeX/代码块渲染、General/Code/Study/Write 模式）、图像理解（自动配对 mmproj）、Whisper 本地语音输入与指令、文生图（SD-Turbo、FLUX.1 schnell 等）以及 Kokoro 文本转语音。GPU 加速走 Vulkan，支持 Intel/AMD/NVIDIA 并可回退 CPU，模型可跨 GPU/RAM/磁盘分载。模型来自内置校验和验证包、Hugging Face GGUF 搜索或本地 .gguf 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全离线：无账号、无云端、无遥测，离线模式默认开启
- Vulkan GPU 加速兼容 Intel/AMD/NVIDIA，自动回退 CPU
- 内置 Whisper 语音输入与 Kokoro 24 音色文本转语音
- 搜索 Hugging Face GGUF 或直接导入任意 .gguf 文件

## 适用场景

- 无网络环境下在个人电脑上使用 AI 聊天与语音输入
- 本地分析、描述和提问图片内容
- 离线生成图像并将文本转成语音保存为 WAV
- 按内存配置挑选本地运行的 GGUF 模型

## 场景标签

`图像生成` `语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: **A private AI app for Windows and Linux that runs entirely on your PC.**
> L6: Chat, study and code with local models, ask about images, talk with your voice, and create pictures and speech, all 
> L49: - Tap the mic or press Ctrl+M and speak. The built-in Whisper model transcribes on your PC, with voice commands suc

## 星数曲线

```mermaid
xychart-beta
    title "zamin-naqvi/mote 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 12
    line [3, 9, 11, 11]
```

2026-12-28 3 → 2027-01-02 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `af00f08b6e2f` · [字段定义](../../DATASET.md)*
