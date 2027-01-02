# Clara-Vale-Studio/2.5d-story-animation

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Clara-Vale-Studio/2.5d-story-animation) · [官网](https://claravale.studio/skills/2.5d-story-animation) · 组织维护

**给编码智能体安装的 2.5D 故事动画制作技能包**

面向 Codex、Claude Code、Google Antigravity 的技能包，安装后由编码智能体按提示改编场景文件，渲染分层 2D 卡通角色在预渲染背景上的短故事动画。标准渲染读取预计算的关节运动轨迹（源自 CMU Motion Capture），本地混音器合并配音、17 个音效与环境声并输出 MP4 与分轨音频；口型线索需手工标注，无自动对白对口型与长篇连续性引擎。配音生成为可选项，仅限 Apple silicon（Metal）配合 Qwen3-TTS 本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取预计算关节轨迹渲染 225 帧 2.5D 动画，离线运行
- 本地混音器输出 48 kHz 立体声分轨并自动压低环境声
- 可选本地语音生成：Apple silicon + Qwen3-TTS (MLX)
- 提供 Blender Rigify 装配编辑与 BVH 重建路径

## 适用场景

- 用编码智能体生成 16:9 英文旁白短片
- 基于样例工程改编新的故事镜头
- 替换旁白录音并重新混音现有渲染

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Animate a short story in which the characters do the talking with their hands, eyes and posture. This skill gives Co
> L82: A coding agent adapts the scene files for each shot. The demo is a worked example with fixed staging and timing. Ch

## 星数曲线

```mermaid
xychart-beta
    title "Clara-Vale-Studio/2.5d-story-animation 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8818730c7495` · [字段定义](../../DATASET.md)*
