# ZC89757/story-claw

⭐ 44 · TypeScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/ZC89757/story-claw) · [官网](https://zc89757.github.io/story-claw/) · 个人维护 · 中文 README

**开源小说转短视频流水线：本地渲染短剧/MG/分镜成片**

读取按「第N章 标题.txt」命名的小说文本，经五个阶段（LLM 子代理驱动）改编为带旁白、配乐、音效的短剧集：剧本改编、角色/场景参考图、分镜、语音与音效、视频渲染。角色按剧情阶段维护参考图，配音按角色持久分配。渲染走自托管 ComfyUI + MiniMax H3 工作流（用户自备 GPU），图像走 gpt-image-2/Gemini API。提供 Windows 桌面安装包与 npm CLI，内置 FFmpeg；模型与 GPU 环境不打包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 角色/场景分阶段参考图机制，长篇不逐章重绘
- 按小说持久化的角色配音映射，旁白独立配音
- VLM 门控检查视频片段首尾帧一致性，失败自动重渲
- 断点续跑：按集/按阶段记录进度，重跑只补缺失阶段

## 适用场景

- 把网文批量改编成短剧短视频
- 制作 MG 动画与故事板分镜
- 用自有 GPU 渲染视频避免按秒计费的视频生成 API

## 场景标签

`工作流自动化` `视频生成` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L12: Story Claw is an open-source, AI-powered novel-to-video pipeline for short-drama episodes, MG animation, and storyb
> L41: - **The video model runs on your own GPU.** Rendering is a self-hosted ComfyUI + MiniMax H3 reference-to-video work

## 星数曲线

```mermaid
xychart-beta
    title "ZC89757/story-claw 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 31 --> 45
    line [32, 34, 35, 36, 37, 38, 39, 41, 42, 44, 44]
```

2026-12-03 32 → 2027-01-01 44（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fbed875eefa2` · [字段定义](../../DATASET.md)*
