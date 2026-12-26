# yeufonic/yeufonic

⭐ 84 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/yeufonic/yeufonic) · [官网](https://yeufonic.com) · 个人维护

**本地 YuE2 音乐创作 Web 应用：生成歌曲、翻唱与音乐视频**

为开源音乐模型 YuE2 提供 Web 界面，可从提示词生成歌曲、翻唱自己的录音、制作器乐曲。提供可编辑乐谱、人声/乐器分轨、风格 LoRA 与声音训练、卡拉OK 与音乐视频（需 NVIDIA 卡）。双引擎架构：ComfyUI（YuE2 节点）或 yue2.cpp（GGUF，适配较小 GPU）。提供 Windows 安装包、macOS 磁盘映像（Apple silicon，Metal）、原生 Linux 与 Docker 安装。许可为个人非商业，无云端与账号依赖，外部 LLM 为可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从提示词写歌或翻唱录音，乐谱可编辑并导出 stems/MIDI
- 双引擎：ComfyUI + YuE2 节点，或 yue2.cpp（GGUF）适配较小 GPU
- 风格 LoRA 与录音声音可本地训练或导入
- 内置 MCP 服务器（默认关闭）供 AI agent 以自然语言操作

## 适用场景

- 在自己电脑上从风格与歌词生成完整歌曲
- 录制哼唱并扩写、翻唱或换声
- 训练自己的风格 LoRA 与声音模型
- 分离人声/伴奏制作卡拉OK 与配乐视频

## 场景标签

`微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L31: A web interface for YuE2, the open music
> L36: - **Choose your engine:** ComfyUI with the YuE2 nodes, or yue2.cpp (GGUF) for smaller GPUs.
> L71: Everything runs on one machine, in two parts: the app and the engine. With Docker they are two


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `4c96ad5cb51c` · [字段定义](../../DATASET.md)*
