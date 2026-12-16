# duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer

⭐ 344 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer) · 个人维护

**ComfyUI 插件：为 MiniMax H3 视频/图像工作流生成提示词**

以 ComfyUI 扩展与 Windows 独立版两种形式提供，把简短描述与参考素材（最多 9 张图、3 段视频、3 段音频）转换为可编辑的 MiniMax H3 提示词，视频模式补充时序、镜头运动与声音提示；支持文本、首/末帧、参考、图像编辑、序列拆分与音乐字幕/歌词模式。提示词模型可经 Ollama、Direct GGUF、外部 llama.cpp 或 OpenAI 兼容 API 提供，输出经用户编辑后进入 H3 工作流渲染。文档与界面为英文，模型权重不随插件分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持本地（Ollama/Direct GGUF/外部 llama.cpp）与远程 API 双类提示词模型
- Reference 模式最多 9 图、3 视频、3 音频共 12 个参考文件
- Sequence 模式将一个 brief 拆分为定时片段并逐段细化
- 提供不含 ComfyUI 的 Windows 独立版

## 适用场景

- 为 MiniMax H3 视频生成带镜头与声音提示的工作流提示词
- 用参考图/视频描述角色外观、服装与运动生成图生图/视频提示词
- 把一个创意简报拆成多个定时片段分别细化提示词
- 在无 ComfyUI 环境下用 Windows 独立版撰写提示词

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: H3 Prompt Writer turns a short description and optional references into an editable prompt for MiniMax H3 video and 
> L22: - Local and remote models: Ollama, Direct GGUF, External llama.cpp and API providers.

## 星数曲线

```mermaid
xychart-beta
    title "duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer 星数(近 19 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 310 --> 347
    line [313, 315, 317, 318, 319, 322, 323, 324, 326, 328, 332, 335, 337, 338, 339, 340, 343, 344, 344]
```

2026-11-17 313 → 2026-12-16 344（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `cc650b19d706` · [字段定义](../../DATASET.md)*
