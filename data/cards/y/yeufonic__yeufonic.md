# yeufonic/yeufonic

⭐ 92 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/yeufonic/yeufonic) · [官网](https://yeufonic.com) · 个人维护

**本地运行 YuE2 的音乐创作 Web 界面：写歌、翻唱、训练声线**

为开源音乐模型 YuE2 提供的 Web 界面，在本地 GPU 上运行，无云服务与账号。功能包括从提示词生成歌曲、翻唱录音（转写乐谱后改旋律与和弦）、乐器版、风格 LoRA 与声音的训练/导入、人声分离、母带处理机架、卡拉OK与音乐视频。引擎可选 ComfyUI（YuE2 节点）或 yue2.cpp（GGUF，面向较小 GPU）。默认关闭的 MCP 服务器允许 Claude Code 等 AI agent 以自然语言调用其功能。许可为个人非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两种引擎可选：ComfyUI（YuE2 节点）或 yue2.cpp（GGUF）
- 风格 LoRA 与录音声音可自行训练或导入
- 歌词提取、和声、卡拉OK、母带机架与 stems 分离
- 可选 MCP 服务器供 Claude Code 等 agent 调用

## 适用场景

- 在自己的 PC 上从提示词或录音生成完整歌曲
- 训练自己的声音或风格 LoRA 来制作翻唱
- 从任意曲目分离 stems 并导出供 DAW 使用
- 用本地模型生成配口型的音乐视频

## 场景标签

`微调` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L31: A web interface for YuE2, the open music
> L36: - **Choose your engine:** ComfyUI with the YuE2 nodes, or yue2.cpp (GGUF) for smaller GPUs.
> L74: external LLM for lyrics is optional.

## 星数曲线

```mermaid
xychart-beta
    title "yeufonic/yeufonic 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 83 --> 93
    line [84, 88, 92, 92]
```

2026-12-27 84 → 2027-01-01 92（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `0218bc243585` · [字段定义](../../DATASET.md)*
