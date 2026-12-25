# duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer

⭐ 352 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer) · 个人维护

**为 ComfyUI 中 MiniMax H3 视频与图像工作流生成提示词的工具**

以 ComfyUI 扩展与 Windows 独立版两种形式发布，将简短描述与参考素材（图片、视频、音频，最多 12 个文件）转化为可编辑的 MiniMax H3 视频/图像提示词，视频模式补充时间轴、镜头运动与声音提示；提供 Sequence 分段、媒体编辑与 Music 3 歌词功能。提示词由本地或远程模型生成：可选 Ollama、Direct GGUF、外部 llama.cpp 服务器或 OpenAI 兼容 API，本地路径下请求与媒体留在本机。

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

- 文本、首/尾帧或参考图/视频/音频驱动 H3 Video 提示词生成
- 本地与远程模型后端：Ollama、Direct GGUF、外部 llama.cpp、OpenAI 兼容 API
- Sequence 模式将一个需求拆分为带时间标记的片段并逐段精修
- Windows 独立版可在不运行 ComfyUI 的情况下使用

## 适用场景

- 为 MiniMax H3 视频生成包含镜头运动与音效的完整提示词
- 用参考图片/视频控制角色外观与动作来写提示词
- 把一个创意简报拆成多段分镜提示词逐段调整
- 配合 Ollama 在本地离线生成提示词

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: H3 Prompt Writer turns a short description and optional references into an editable prompt for MiniMax H3 video and 
> L22: - Local and remote models: Ollama, Direct GGUF, External llama.cpp and API providers.

## 星数曲线

```mermaid
xychart-beta
    title "duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 321 --> 354
    line [323, 324, 326, 328, 332, 335, 337, 338, 339, 340, 343, 344, 343, 344, 346, 348, 351, 352, 352]
```

2026-11-26 323 → 2026-12-25 352（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d60fdb486e5d` · [字段定义](../../DATASET.md)*
