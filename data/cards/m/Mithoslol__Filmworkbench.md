# Mithoslol/Filmworkbench

⭐ 34 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Mithoslol/Filmworkbench) · 个人维护 · 中文 README

**在你自己的电脑上用 agent 生成 AI 短片的工具**

Filmworkbench 是一套面向本地 AI 短片制作的工具与场景配方集合：用户在聊天中描述构思，由 Claude Code、Codex 或本地 LLM agent 规划镜头、生成提示并检查片段衔接；视频由 ComfyUI 中的 MiniMax H3 在本地 GPU 渲染，分三阶段从 960×544 到 1080p 乃至 4K，片段之间相互衔接并带对白与声音。内置针对常见缺陷的五项检查。需要 ComfyUI、约 55 GB 模型文件与 NVIDIA 显卡，AMD/Apple/Intel 支持为实验性。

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

- agent 规划镜头、写提示并检查片段，支持 Claude Code、Codex 或本地 LLM
- 三阶段流水线：960×544 初片→1080p 母版→可选 4K
- 场景内片段相互衔接，保持角色与房间一致性，带对白与声音
- 基于 12 部 AI 影片中 67 处观众发现的缺陷建立五项检查

## 适用场景

- 在自己电脑上用自然语言生成带对白的多镜头短片
- 把短片从 960×544 逐步精修到 1080p 或 4K
- 一步步审批每个镜头，与 agent 共同打磨剧本与角色

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Describe your idea in chat.** Your agent plans the shots and checks the clips. MiniMax H3 renders the film with di
> L35: 1. **Generate the film.** MiniMax H3 runs in ComfyUI on your GPU. Each clip in a scene picks up where the previous 

## 星数曲线

```mermaid
xychart-beta
    title "Mithoslol/Filmworkbench 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 16 --> 34
    line [17, 25, 29, 30, 31, 33, 33]
```

2026-12-12 17 → 2026-12-19 33（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0001d62c6d38` · [字段定义](../../DATASET.md)*
