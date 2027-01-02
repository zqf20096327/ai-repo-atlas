# Clara-Vale-Studio/roblox-animation

⭐ 62 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Clara-Vale-Studio/roblox-animation) · [官网](https://claravale.studio/skills/roblox-animation) · 组织维护

**指导 AI Agent 用代码生成 Roblox 风格竖版 3D 短片的技能**

以 Agent Skill 形式提供的视频生产工具链：将故事或剧本交给 Codex、Claude Code 或 Google Antigravity，按技能指引完成剧本写作、分镜编排、Three.js 场景搭建与 Remotion 本地渲染，并做画面审查。内置示例短片含剧本、镜头计划、旁白与词级字幕时间轴，可在无 AI 账号、无 TTS 请求、无 API key 的情况下渲染。语音默认走 Microsoft Edge TTS，也可用自录音频（本地对齐可能下载 Whisper 模型）。需 macOS/Linux、Node.js 22+、Python 3.12、FFmpeg 与支持 WebGL 的 Chrome。独立项目，与 Roblox Corporation 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 安装到 ~/.agents、~/.claude 等技能目录，由 Codex/Claude Code/Antigravity 调用
- Three.js 建场景 + Remotion 本地渲染，无需 Blender 或 Roblox Studio
- 示例项目可离线渲染，不需要 AI 账号或 API key
- 支持 Edge TTS 旁白、自录音频、词级字幕与音效/钢琴配乐

## 适用场景

- 把一个故事想法交给编程 Agent 生成带旁白的竖版短片
- 已有剧本时让 Agent 按文本逐镜头导演并渲染 MP4
- 通过 CLI 脚本批量产出短片并复用画面重混音轨

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: Turn a story idea or a script into a vertical, narrated 3D short. The **Roblox Animation Skill** guides Codex, Claud
> L17: ## Install with a prompt
> L83: - **Edge TTS** sends script text to Microsoft. Defaults are `en-US-ChristopherNeural` and `+20%`.

## 星数曲线

```mermaid
xychart-beta
    title "Clara-Vale-Studio/roblox-animation 星数(近 8 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 63
    line [4, 17, 18, 19, 48, 53, 58, 58]
```

2026-12-25 4 → 2027-01-02 58（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6d9240a9a161` · [字段定义](../../DATASET.md)*
