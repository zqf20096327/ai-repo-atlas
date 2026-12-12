# ezragoodluck/movie-as-code

⭐ 6 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ezragoodluck/movie-as-code) · 个人维护

**声明式 AI 短片制作流水线，带关键帧质检门控**

将 30 秒 AI 动画短片作为版本化构建产物来管理：以 storyboard.json 声明风格圣经、镜头与音频，经模式与连续性校验后生成关键帧，再经 0-VLM 接触表硬门控（5 项视觉连续性检查）拦截后进入视频生成，最后由本地 FFmpeg 拼装（含转场、响度归一、字幕烧录）。面向批量制作序列化 AI 短片的创作者，后端可插拔（xAI Grok Imagine 云端 / ComfyUI 本地 GPU）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明式 storyboard.json 驱动整条生成-校验-拼装流水线
- 0-VLM 接触表硬门控：5 项连续性检查不通过则阻止视频渲染
- 尾帧冻结检测：0%/33%/66%/100% 采样 + 像素 diff
- 可插拔后端适配器：xAI Grok Imagine 与 ComfyUI，拼装走本地 FFmpeg

## 适用场景

- 批量制作角色形象一致的 30 秒 AI 短片
- 在生成视频前拦截有缺陷的关键帧以节省 API/GPU 开销
- 用本地 FFmpeg 免费完成最终拼装与字幕烧录

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: **Declarative AI short-film production pipeline** built around **hard visual QA gates**, **pluggable xAI Grok Imagin
> L22: 2. **Burning video credits on flawed keyframes** — solved by a **0-VLM Contact-Sheet Hard Gate** (`contact_sheet_re

## 星数曲线

```mermaid
xychart-beta
    title "ezragoodluck/movie-as-code 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-12 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `ec770134c23f` · [字段定义](../../DATASET.md)*
