# Kanvis-chen/kanvis-video

⭐ 56 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Kanvis-chen/kanvis-video) · [官网](https://kanvis-chen.github.io/kanvis-homepage/open/?tab=workbench) · 个人维护 · 中文 README

**给内容创作者：把中文长文变成可导演、可编辑的视频项目流水线**

Kanvis Video 是 Kanvis System 的开源视频能力层，以 Codex Skill（kanvis-article-to-video）为编排入口，将中文长文、公众号文章、Markdown 经过原文保真、口播改写、语义分镜、信息图、字幕与多语种配音路径，生成可编辑视频项目，交给本地 Kanvis Studio 工作台做画布编辑、多轨时间轴调整、质检与渲染。声音与数字人环节通过可替换适配器接入 HeyGen/ElevenLabs/MiniMax 或本地 CosyVoice；支持 off/confirm/auto 三种付费策略与发布门禁。不是托管服务，需自备 Codex 环境、Node.js 20+、ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- article-to-video 流水线：原文保真、口播改写、语义分镜、信息图、人物 PIP
- Kanvis Studio 本地工作台：可视化画布、剪映对齐多轨时间轴、AI 辅助字幕编辑、本地渲染
- voice/avatar 适配器可替换，支持本地 CosyVoice，无付费额度时可 Mock 运行
- 发布门禁：分辨率/FPS/音轨/授权状态检查加人工视觉审核

## 适用场景

- 把公众号文章或课程稿批量制作成有画面结构的视频
- 在本地检查和微调 Agent 生成的视频工程
- 用本地 CosyVoice 替代云端配音以控制成本
- 按平台要求做 AI 合成内容的授权与披露检查

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L25: Kanvis Video 是 Kanvis System 中开源的视频制作能力层：用 Codex Skill 把长文、课程稿和知识库内容变成可导演、可检查、可发布的视频项目，再交给 Kanvis Studio 本地检查和编辑。
> L135: 这是一个 **Codex 编排 Skill**，不是托管服务，也不捆绑 HeyGen、MiniMax 或其他平台的 SDK、账号与额度。

## 星数曲线

```mermaid
xychart-beta
    title "Kanvis-chen/kanvis-video 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-18", "2026-12-05", "2026-12-06"]
    y-axis "stars" 50 --> 57
    line [51, 52, 54, 55, 56, 56]
```

2026-11-06 51 → 2026-12-06 56（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c62656b298a7` · [字段定义](../../DATASET.md)*
