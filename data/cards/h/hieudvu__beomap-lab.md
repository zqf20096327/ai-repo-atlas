# hieudvu/beomap-lab

⭐ 22 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/hieudvu/beomap-lab) · [官网](https://www.youtube.com/@beomaplab) · 个人维护

**AI 视频/动画实验的 Claude Code 技能与脚本集**

来自 beomap 频道的一组 Claude Code 技能（SKILL.md）、脚本与实验记录，围绕 AI 动画与视频制作流程：竖屏短片的分镜与提示词写作、在 Google Colab GPU 上通过 ComfyUI 运行开源权重模型 MiniMax-H3 并自动启停虚拟机、把 Blender 预演相机导出给多个 AI 视频模型跟随。通过 git clone 复制到 ~/.claude/skills 安装，也可被 Codex、Gemini 等其他 agent 直接读取。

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

- zelva-animated 技能生成 9:16 竖屏叙事短片的分镜与逐词字幕提示词
- h3-colab 一条命令分配 Colab GPU、安装模型、运行剪辑并停止虚拟机
- blender-camera-to-ai-video 提供 Blender 预演相机脚本与逐秒提示词，对接多个 AI 视频模型
- SKILL.md 格式可被 Codex、Antigravity、Gemini 等其他 agent 直接读取

## 适用场景

- 用 Claude Code 工作流制作动画风格竖屏短片
- 在 Colab GPU 上低成本运行 MiniMax-H3 生成视频
- 让 AI 视频模型遵循 Blender 中规划的相机运动

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Skills, scripts and notes from the beomap lab channel: one software engineer
> L7: ## Skills
> L29: Other agents (Codex, Antigravity, Gemini) can read `SKILL.md` directly as instructions.

## 星数曲线

```mermaid
xychart-beta
    title "hieudvu/beomap-lab 星数(近 16 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 23
    line [3, 4, 6, 7, 8, 9, 11, 13, 16, 17, 18, 19, 20, 21, 22, 22]
```

2026-12-05 3 → 2027-01-02 22（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b7578f0a77f9` · [字段定义](../../DATASET.md)*
