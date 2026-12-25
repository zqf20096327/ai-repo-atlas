# Mithoslol/Filmworkbench

⭐ 43 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Mithoslol/Filmworkbench) · 个人维护

**在自己电脑上用 Agent 与 ComfyUI 生成有对白的 AI 短片**

面向想在本地制作 AI 短片的用户：用户在聊天中描述想法，Agent（Claude Code、Codex 或本地 LLM）规划镜头、写提示词并检查片段，MiniMax H3 在 ComfyUI 中用本机 GPU 渲染带对白和声音的片段。三阶段流程：960×544 初片、1080p 精修、可选 4K；场景内片段相互衔接以保持角色与房间一致，并内置 5 项缺陷检查。需 ComfyUI、模型许可及约 55 GB 模型文件；官方测试环境为 RTX 5090，8 GB 显卡可跑两段 stage 1 片段。以 ZIP 发布包提供。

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

- Agent 规划镜头、渲染并检查片段的完整流程（八个场景配方）
- 场景内片段相互衔接，保持角色与房间一致并支持正反打对白
- 三阶段产出：960×544 初片、1080p 精修、可选 4K
- 针对 5 类观众可见缺陷的内置检查，本地 LLM 可参与

## 适用场景

- 在自己的 GPU 上生成几分钟长、带对白和音效的短片
- 与 Agent 逐步协作开发角色与剧本并逐段确认
- 已有素材图片，让 Agent 衔接片段并做后续精修

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L1: # Filmworkbench: make AI short films on your own computer, with Claude Code, Codex or a local LLM
> L33: Describe a film in your own language to Claude Code, OpenAI Codex or an agent running a local LLM. Filmworkbench gi
> L35: 1. **Generate the film.** MiniMax H3 runs in ComfyUI on your GPU. Each clip in a scene picks up where the previous 

## 星数曲线

```mermaid
xychart-beta
    title "Mithoslol/Filmworkbench 星数(近 12 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 15 --> 45
    line [17, 25, 29, 30, 31, 33, 34, 39, 40, 41, 42, 43]
```

2026-12-12 17 → 2026-12-25 43（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `aa4440dbb5c3` · [字段定义](../../DATASET.md)*
