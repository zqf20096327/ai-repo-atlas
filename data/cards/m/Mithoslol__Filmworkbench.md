# Mithoslol/Filmworkbench

⭐ 43 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Mithoslol/Filmworkbench) · 个人维护 · 中文 README

**在自己电脑上用 agent 编排 ComfyUI 生成分镜对白短片**

面向想在本地制作 AI 短片的个人用户：用户在聊天中描述影片，agent（Claude Code、Codex 或本地 LLM）规划镜头、编写提示词并检查片段，MiniMax H3 在 ComfyUI 中于本地 GPU 上渲染 960×544 带对白与声音的成片，再可选精修至 1080p/4K。核心机制包括片段接续生成、角色与场景一致性维护、基于 67 类常见缺陷的五项检查，以及三阶段渲染流水线。要求 NVIDIA 显卡（AMD/Apple/Intel 为实验性）、约 55 GB 模型文件，且 MiniMax H3 许可在部分国家/地区需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 规划镜头、编写提示词并检查片段，用户通过聊天描述影片
- 三阶段流水线：960×544 成片→1080p 精修→可选 4K
- 片段在场景内接续生成，保持角色与房间跨镜头一致
- 针对 67 类观众可见缺陷构建的五项片段检查

## 适用场景

- 在自己电脑上生成有对白和声音的多场景短片
- 用本地 LLM 而非云端订阅来驱动影片制作流程
- 小显存显卡上运行精简版流水线或 Quick HD 模式

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Describe your idea in chat.** Your agent plans the shots and checks the clips. MiniMax H3 renders the film with di
> L33: Describe a film in your own language to Claude Code, OpenAI Codex or an agent running a local LLM. Filmworkbench gi
> L35: 1. **Generate the film.** MiniMax H3 runs in ComfyUI on your GPU. Each clip in a scene picks up where the previous 

## 星数曲线

```mermaid
xychart-beta
    title "Mithoslol/Filmworkbench 星数(近 13 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 15 --> 45
    line [17, 25, 29, 30, 31, 33, 34, 39, 40, 41, 42, 43, 43]
```

2026-12-12 17 → 2026-12-26 43（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7ff1bfe6861b` · [字段定义](../../DATASET.md)*
