# adhika26/skill-vidio-animation-roblox

⭐ 18 · JavaScript · 推送 2026-12-20 · [GitHub](https://github.com/adhika26/skill-vidio-animation-roblox) · 个人维护

**给 coding agent 用的 Roblox 风 3D 方块动画视频制作技能**

Blok Cerita 是一个 agent skill 包，指导 Claude/Claude Code/OpenCode/Codex 等编程代理将原创 Roblox 风格 3D 方块动画制作为 9:16 竖屏视频（默认 720×1280、30fps）。流程分四步：规划连播剧集、逐集生成 Gemini 制作 brief、用户自备旁白与角色配音、代理本地渲染场景与特效并同步语音、绘制 named captions、导出成片。渲染在本地进行，使用 Three.js、Playwright Core 与 FFmpeg，无需 Blender 或 Roblox Studio，也不调用 Gemini 或 ElevenLabs 的 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段工作流：剧集规划→逐集 brief→自备配音→本地渲染导出
- 本地渲染不依赖 Blender/Roblox Studio，使用 Three.js + Playwright + FFmpeg
- 规划与 prompt 写作阶段无需任何 API key
- 支持 Claude.ai Skills 上传与 Claude Code/OpenCode/Codex 安装

## 适用场景

- 制作 TikTok/Shorts/Reels 竖屏 3D 方块动画短片
- 用自录或 ElevenLabs 配音制作多角色剧情系列
- 通过 coding agent 本地批量渲染动画片段

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Blok Cerita** adalah agent skill untuk membuat **animasi Roblox gaya 3D block** menjadi **video vertikal 9:16** (Y
> L30: 4. **Render lokal** — agent menulis scene dan efek, menyinkronkan suara, menggambar named captions, memeriksa frame
> L99: Planning and prompt writing require no API keys. Rendering requires a coding agent with file and process access, No

## 星数曲线

```mermaid
xychart-beta
    title "adhika26/skill-vidio-animation-roblox 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 16
    line [3, 4, 7, 8, 10, 13, 14, 15, 15]
```

2026-12-21 3 → 2027-01-02 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9d7c7b9114b4` · [字段定义](../../DATASET.md)*
