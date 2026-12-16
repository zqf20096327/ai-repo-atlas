# paipiange/gongzuotai

⭐ 245 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/paipiange/gongzuotai) · 个人维护 · 中文 README

**内容创作者的多平台 AI 文案配图视频工作台**

以 DeepSeek Harness 插件形式运行的本地优先内容创作工作台，提供 AI 文章、标题、营销文案、小红书工作台、图片生成与视频生成，并覆盖素材管理、发布历史、待发布清单与 SQLite 持久化任务队列。视频走本地 Remotion + Three.js 渲染或 ComfyUI 出帧，不接付费文生视频供应商；未配置模型时不伪造结果。安装需钉版本号并注意 pnpm minimumReleaseAge 门控与 better-sqlite3 的 Electron ABI 匹配问题。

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

- 公众号/小红书/知乎/头条多平台文案与图片生成
- 视频双引擎：Remotion + Three.js 本地渲染或 ComfyUI 出帧
- SQLite 持久化生成队列：断点续跑、并发限制、重试
- Q 版情侣漫画可同步微信公众号草稿或导出贴图包

## 适用场景

- 为公众号和小红书批量生成文案与配图
- 本地渲染带字幕、音乐、数字人的视频
- 管理发布历史与待发布清单，手动确认群发

## 场景标签

`AI 写作` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: > A local-first AI content studio running as a DeepSeek Harness plugin — copywriting, images, video and Q-version co
> L9: 面向 DeepSeek Harness 的本地优先 AI 内容创作工作台。当前已打通原生插件入口、AI 文字/图片/本地视频生成、持久化后台任务、素材与备份、公众号漫画、发布历史和待发布清单。
> L68: - AI 文章、图片、视频、标题、营销文案、小红书工作台界面。

## 星数曲线

```mermaid
xychart-beta
    title "paipiange/gongzuotai 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 268
    line [6, 8, 9, 11, 12, 13, 14, 44, 141, 190, 217, 233, 245]
```

2026-11-27 6 → 2026-12-16 245（+239）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-27 · 置信度 high · 依据 README sha `fe0badc71446` · [字段定义](../../DATASET.md)*
