# Mithoslol/Filmworkbench

⭐ 46 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Mithoslol/Filmworkbench) · 个人维护 · 中文 README

**在自己电脑上用 agent 与 ComfyUI 生成带对白的 AI 短片**

一套供 Claude Code、OpenAI Codex 或本地 LLM agent 使用的短片制作工作台：用户用自然语言描述影片，agent 依据内置工具与八个场景配方规划镜头、编写提示并检查片段衔接。视频由 MiniMax H3 在本机 ComfyUI 中渲染，片段间可延续前后帧以保持角色与场景一致，默认输出 960×544，可精修至 1080p 或 4K，含对白与声音。安装需下载 ZIP 解压后交由 agent 完成设置，约需 55 GB 模型文件与 ComfyUI；MiniMax H3 许可证在欧盟、英国、韩国和美国以外才授予权利。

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

- 片段延续式生成：场景内各片段从上一片段结尾继续，保持角色与房间一致
- 三阶段流程：960×544 首版、1080p 精修、可选 4K
- 基于 67 个观众发现的缺陷建立五项片段检查
- Quality/Fast 两种模式，Fast 以 768p 单次渲染再由 CPU 放大

## 适用场景

- 在本机 GPU 上生成有对白和音效的多镜头短篇叙事视频
- 让 agent 自主规划镜头并检查片段衔接，逐步产出完整短片
- 为已有角色与场景制作延续性短片或多集内容

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Describe your idea in chat.** Your agent plans the shots and checks the clips. MiniMax H3 renders the film with di
> L35: 1. **Generate the film.** MiniMax H3 runs in ComfyUI on your GPU. Each clip in a scene picks up where the previous 
> L114: - **A graphics card.** Best is one from NVIDIA. AMD, Apple and Intel are experimental, and we couldn't test them. 

## 星数曲线

```mermaid
xychart-beta
    title "Mithoslol/Filmworkbench 星数(近 15 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 15 --> 48
    line [17, 25, 29, 30, 31, 33, 34, 39, 40, 41, 42, 43, 45, 46, 46]
```

2026-12-12 17 → 2027-01-02 46（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8d13f2d34d22` · [字段定义](../../DATASET.md)*
