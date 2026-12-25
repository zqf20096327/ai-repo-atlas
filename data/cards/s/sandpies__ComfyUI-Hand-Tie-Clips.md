# sandpies/ComfyUI-Hand-Tie-Clips

⭐ 19 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/sandpies/ComfyUI-Hand-Tie-Clips) · 个人维护 · 中文 README

**ComfyUI 节点包：将 MiniMax H3 生成链式串成连续视频**

面向 ComfyUI 的节点包，围绕 MiniMax H3 视频模型工作：以镜头卡（5–15 秒/卡）组织脚本，通过 motion_context 或 sand_tie 机制把多次生成衔接为无剪切长镜头，提供参考图轨道、无损缓存与单镜头重生成、2 MP 放大与去绳化处理。5.0 加入 Assistant 标签页，可接本地写作模型（LM Studio/Ollama 等）或在线 API key，也支持外部 MCP agent 以卡片形式提修改建议。核心链无需 pip 包，可选功能需另行安装依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- sand_tie 模式把多 hop 合成渲染为一段无剪切长镜头
- 无损 per-hop 缓存，支持单镜头 retake 与 Fix a part 局部重绘
- Assistant 可接本地模型（Ollama/LM Studio/vLLM 等）或在线 API，API key 仅存本地
- 支持外部 AI agent（Claude Code 等 MCP 程序）以只读建议卡片参与

## 适用场景

- 把一首歌做成一条不剪切的一镜到底 MV
- 用角色参考图批量生成多镜头连续短片
- 对成品镜头中的某一句台词或片段做局部重绘
- 1–3 张照片生成节奏剪辑的竖版/横版广告短片

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L14: **Multi-shot studio for MiniMax H3, in one ComfyUI node.**
> L105: The **Assistant** tab (called Write before 5.0) talks to an AI writer of your choice, picked under **Setup**:

## 星数曲线

```mermaid
xychart-beta
    title "sandpies/ComfyUI-Hand-Tie-Clips 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-06", "2026-12-16", "2026-12-25"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-11-26 16 → 2026-12-25 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `45dd4c4c5d45` · [字段定义](../../DATASET.md)*
