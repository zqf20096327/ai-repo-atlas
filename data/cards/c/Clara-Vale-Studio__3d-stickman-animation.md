# Clara-Vale-Studio/3d-stickman-animation

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Clara-Vale-Studio/3d-stickman-animation) · [官网](https://claravale.studio/skills/3d-stickman-animation) · 组织维护

**供 Agent 使用的 3D 火柴人短片生成技能包**

Clara Vale Studio 发布的开源 Agent Skill：将短故事转换为竖版动画短片，含手绘角色姿态脚本、3D 场景、镜头编排、合成配乐与逐词字幕。用户在 Codex、Claude Code、Gemini CLI 等客户端中安装该技能，由助手生成 story 与 shot list，再用 Python 3.10+ 生成可编辑项目与离线 HTML 分镜；最终 1080×1920 MP4 需本机安装 Blender 5.0 与 FFmpeg 后本地渲染。不调用付费视频生成 API；旁白可选经 edge-tts 使用微软在线语音服务。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 SKILL.md 形式接入 Codex/Claude Code/Gemini CLI 等 Agent 客户端
- 纯代码生成角色、3D 场景、镜头、配乐与字幕，无需付费视频生成 API
- 离线 HTML 分镜仅需标准 Python，渲染需 Blender 5.0 与 FFmpeg
- 旁白可选通过 edge-tts 调用微软在线语音服务

## 适用场景

- 把一个短故事提示词交给 Agent 生成分镜与竖版动画短片
- 本地批量渲染 1080×1920 竖版视频
- 为 Agent 客户端扩展视频制作能力

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: An open-source Agent Skill by Clara Vale Studio. Turn a short story into a vertical film with hand-coded character a
> L11: Use Codex, Claude Code or Google Antigravity to turn a prompt or script into an editable short. Choose the output y
> L23: The assistant can write the story and shot list in chat. With Python it can also create an editable project and an 

## 星数曲线

```mermaid
xychart-beta
    title "Clara-Vale-Studio/3d-stickman-animation 星数(近 8 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7 --> 23
    line [8, 10, 12, 13, 15, 18, 22, 22]
```

2026-12-25 8 → 2027-01-02 22（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4af16152a4fb` · [字段定义](../../DATASET.md)*
