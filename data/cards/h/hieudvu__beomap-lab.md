# hieudvu/beomap-lab

⭐ 18 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/hieudvu/beomap-lab) · [官网](https://www.youtube.com/@beomaplab) · 个人维护

**为 Claude 用户提供 AI 动画短视频制作技能与实验笔记**

个人频道 beomap lab 的技能、脚本与笔记仓库，记录用 AI 制作动画与视频的实验方法。包含两个技能：`zelva-animated` 按 Zelva Studio 镜头语法生成竖版真事/冷知识短视频（9:16、60–100 秒、旁白与逐词字幕）的故事板与提示词；`h3-colab` 提供一条命令在 Google Colab GPU 上于 ComfyUI 中运行开源权重模型 MiniMax-H3 并在结束后释放虚拟机。技能通过 git clone 复制到 ~/.claude/skills 安装，也可被 Codex、Gemini 等其他 agent 直接读取 SKILL.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `zelva-animated`：生成竖版短视频的故事板、提示词与逐帧测量方法
- `h3-colab`：一键在 Colab GPU 上运行 ComfyUI + MiniMax-H3 并自动停机
- SKILL.md 格式，可被 Codex、Antigravity、Gemini 等其他 agent 直接读取
- 附 Zelva Studio 镜头语法研究笔记（镜头规则与提示词顺序）

## 适用场景

- 用 AI 制作竖版 60–100 秒的动画真事短视频
- 在 Google Colab 上免本地 GPU 运行 MiniMax-H3 生成视频片段
- 为其他 agent 框架复用这两份 SKILL.md 技能说明

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Skills, scripts and notes from the beomap lab channel: one software engineer
> L7: ## Skills
> L11: |`zelva-animated`|Writes, storyboards and prompts an animated true-story / strange-fact vertical Short (9:16, 60–10

## 星数曲线

```mermaid
xychart-beta
    title "hieudvu/beomap-lab 星数(近 12 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 2 --> 19
    line [3, 4, 6, 7, 8, 9, 11, 13, 16, 17, 18, 18]
```

2026-12-05 3 → 2026-12-24 18（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `88d24c6dc256` · [字段定义](../../DATASET.md)*
