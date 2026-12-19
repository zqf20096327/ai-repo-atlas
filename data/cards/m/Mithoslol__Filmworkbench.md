# Mithoslol/Filmworkbench

⭐ 33 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Mithoslol/Filmworkbench) · 个人维护

**让 Agent 在本地用 ComfyUI+MiniMax H3 生成多镜头对白短片**

Filmworkbench 是一套本地 AI 短片制作工作台：用户对聊天 Agent（Claude Code、OpenAI Codex 或本地模型）描述影片需求，Agent 负责写剧本、规划场景与镜头、逐条检查片段；视频模型 MiniMax H3 经由 ComfyUI 在本地显卡上渲染画面与声音。工作流分三个阶段：960×544 快速成片、1080p、4K，逐级精化同一批素材而不重新生成。针对 67 种常见缺陷内置五项检查机制。需 RTX 5090（32GB）与 128GB 内存，模型文件约 55–79GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Agent 全流程驱动：写故事、规划镜头、生成并审查片段
- 三阶段工作流（960×544→1080p→4K），同一素材逐级精化
- 基于 67 个观众发现缺陷建立的五项检查机制
- 支持任意语言的对白与多语言交互

## 适用场景

- 本地离线生成三分钟级别带对白的 AI 短片
- 用自然语言逐段控制影片生成与审查节奏
- 对已有快速成片继续升格到 1080p 或 4K

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Tell a chat agent what film you want. The agent (Claude Code, OpenAI Codex or a local model) writes the story, plans
> L36: - **Graphics card:** tested only on an NVIDIA RTX 5090 (32 GB) with 128 GB RAM on Windows. Nobody has tested smalle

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e0f8da5f230f` · [字段定义](../../DATASET.md)*
