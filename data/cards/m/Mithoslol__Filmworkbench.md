# Mithoslol/Filmworkbench

⭐ 39 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Mithoslol/Filmworkbench) · 个人维护 · 中文 README

**在自己电脑上用 AI agent 制作带对白短片的工具集**

Filmworkbench 以 ZIP 发布，用户在 agent（Claude Code、Codex 或本地 LLM）中打开并按提示词驱动：agent 负责规划镜头、写提示词并检查片段衔接，MiniMax H3 在 ComfyUI 中于本地 GPU 渲染视频。三阶段流程产出 960×544 初剪、1080p 与可选 4K；片段在场景内首尾衔接以保持角色与房间一致，并内置针对 67 类已观察缺陷的检查。约需 55 GB 模型文件，NVIDIA 显卡为推荐路径，AMD/Apple/Intel 为实验性支持。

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

- agent 规划镜头、逐片段检查并重拍，跨镜头保持角色与场景一致
- 三阶段流程：960×544 初剪、1080p master、可选 4K，同一素材可后期精修
- 含 8 个场景配方教程、新手页与小显存（8 GB 卡级别）说明
- Quick HD 在 CPU 上放大输出 1080p 快速导出

## 适用场景

- 在自己电脑上生成带对白和声音的 AI 短片
- 用对话逐步与 agent 共同打磨剧本和镜头
- 小显存显卡环境下尝试短片渲染并预估耗时

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Describe your idea in chat.** Your agent plans the shots and checks the clips. MiniMax H3 renders the film with di
> L33: Describe a film in your own language to Claude Code, OpenAI Codex or an agent running a local LLM. Filmworkbench gi
> L35: 1. **Generate the film.** MiniMax H3 runs in ComfyUI on your GPU. Each clip in a scene picks up where the previous 

## 星数曲线

```mermaid
xychart-beta
    title "Mithoslol/Filmworkbench 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 15 --> 41
    line [17, 25, 29, 30, 31, 33, 34, 39]
```

2026-12-12 17 → 2026-12-21 39（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1ea38dc54043` · [字段定义](../../DATASET.md)*
