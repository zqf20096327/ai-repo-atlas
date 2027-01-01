# SandeshYaar/zack-style-ai-video

⭐ 40 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/SandeshYaar/zack-style-ai-video) · [官网](https://www.sandeshagrawal.tech/links) · 个人维护 · 中文 README

**把一个问题变成 3D 科普短视频的 agent 制作流水线**

以 agent skill（SKILL.md）形式提供的 3D 动画科普短视频生产流水线：输入一个话题，经趋势调研、脚本与分镜（beats.json）、角色一致性参考图、关键帧生成、图像到视频动画、旁白合成，最后由本地 ffmpeg 剪辑带字幕与音效的竖屏 final.mp4。通过 MuAPI 平台调用各模型，需配置 MUAPI_API_KEY，生成阶段产生服务商费用；在 beat 图与视觉方向确认处设计有人工审批节点。可在 Antigravity、Codex、Cursor 等编码 agent 中运行，也可手动逐阶段执行脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单话题驱动的 beats.json 全流程项目结构，含趋势调研到成片 6 个阶段
- nano-banana-2/flux-dev 关键帧与 veo3.1 图生视频动效，均有 fallback 模型
- minimax-speech-2.6-turbo 旁白 + 本地 ffmpeg 后期剪辑字幕音效
- beat 图与视觉方向两处人工审批节点后再进入高价生成阶段

## 适用场景

- 让编码 agent 根据一个科学/医学问题自动产出竖屏 3D 科普短片
- 批量生成好奇心钩子风格的短视频脚本与分镜
- 手动逐阶段跑脚本控制视频各制作环节

## 场景标签

`视频生成` `语音合成` `AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: **Zack D Films AI Video Generator** is an agent-native production pipeline for fast, curiosity-driven 3D shorts. Gi
> L16: It runs through the **MuAPI platform** (`api.muapi.ai`) with local **Python** and **ffmpeg**, and can be used from 
> L92: |Production stage|Integration|Output|

## 星数曲线

```mermaid
xychart-beta
    title "SandeshYaar/zack-style-ai-video 星数(近 8 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 28 --> 41
    line [29, 31, 32, 33, 35, 39, 40, 40]
```

2026-12-23 29 → 2027-01-01 40（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8326f2f511b9` · [字段定义](../../DATASET.md)*
