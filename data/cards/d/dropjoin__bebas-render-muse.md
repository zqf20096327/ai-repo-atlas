# dropjoin/bebas-render-muse

⭐ 5 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/dropjoin/bebas-render-muse) · 个人维护

**给 AI agent 的竖版视频本地渲染技能**

面向 AI agent 的视频生成技能：用 Python + Pillow + ffmpeg 在本机以代码方式程序化渲染 1080x1920 竖版视频（30fps H.264），不调用外部 AI 视频服务，因此不受区域/IP 限制。功能含吉祥物角色动画（眨眼、挥手、嘴型随音量同步）、逐词字幕、生成配乐、可选合并本地 mp3 旁白。核心为单个 render.py 文件；可作为 agent skill 放入技能目录使用，也可经 GitHub Actions 在线渲染。README 明确说明它是程序化动画渲染器而非 AI 视频生成模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 render.py，程序化渲染 1080x1920 竖版视频
- 吉祥物角色动画与旁白音量驱动的嘴型同步
- 支持合并本地 mp3 旁白与逐词字幕
- 提供 GitHub Actions workflow，渲染产物以 artifact 返回

## 适用场景

- 让 agent 技能自动产出 Shorts/Reels/TikTok 竖版短视频
- 在无法访问外部 AI 视频服务的环境下本地渲染视频
- 在 GitHub Actions 中批量渲染短视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L9: An agent skill for making vertical videos right on your own machine,
> L59: ## As an agent skill
> L76: This is a procedural animation renderer, not an AI video

## 星数曲线

```mermaid
xychart-beta
    title "dropjoin/bebas-render-muse 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-18 4 → 2026-12-24 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `e0a0bf21539e` · [字段定义](../../DATASET.md)*
