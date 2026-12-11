# martinsommer3-oss/Filmworkbench

⭐ 17 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/martinsommer3-oss/Filmworkbench) · 个人维护

**用 chat agent 写作、渲染并审查多场景 AI 短片的工作台**

Filmworkbench 是一套在本地生成 AI 短片的工作流：chat agent（Claude Code、Codex 或本地模型）根据用户想法写作剧本、规划房间与镜头，通过 ComfyUI 调用 MiniMax H3 视频模型在有对白的片段上渲染画面与声音，并由独立审查 agent 执行五类检查。流程分三阶段：960×544 快速成片、1080p 与 4K 精修，各阶段复用已有素材。仅测试于 RTX 5090（32 GB）与 128 GB 内存环境。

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

- 三阶段流水线：960×544 快速成片、1080p、4K，各阶段精修既有素材而非重拍
- 独立审查 agent 对计划、图片、片段、场景与成片执行五类检查
- 跨镜头保持角色与房间一致，支持对白与正反打镜头
- 支持 pi-H3 快速模式与分步确认等可选流程

## 适用场景

- 本地生成带对白的多场景 AI 短片
- 用自己母语描述故事并让角色说该语言
- 先生成快速成片、之后升级到 1080p 或 4K

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Tell a chat agent what film you want. The agent (Claude Code, OpenAI Codex or a local model) writes the story, plans
> L36: - **Graphics card:** tested only on an NVIDIA RTX 5090 (32 GB) with 128 GB RAM on Windows. Nobody has tested smalle

## 星数曲线

```mermaid
xychart-beta
    title "martinsommer3-oss/Filmworkbench 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-10 17 → 2026-12-11 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `a0bb2fe94766` · [字段定义](../../DATASET.md)*
