# moocj/yt-remove-ai-chapters

⭐ 43 · JavaScript · MIT · 推送 2026-10-31 · [GitHub](https://github.com/moocj/yt-remove-ai-chapters) · 个人维护

**移除 YouTube AI 生成视频章节的浏览器用户脚本**

一个用户脚本（userscript），通过脚本管理器（Tampermonkey/Violentmonkey/Greasemonkey/Userscripts 等）在浏览器中运行，移除 YouTube 自动添加的 AI 生成视频章节，保留视频创作者自行添加的章节。动机是这类自动章节信息量不足、可能剧透并影响拖动进度条。提供 greasyfork 直接安装、Firefox 扩展安装及手动安装三种途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅移除 AI 生成的章节，保留创作者添加的章节
- 支持 greasyfork 安装与 Firefox 扩展安装
- 支持 Safari/Chrome/Firefox/Edge 多浏览器

## 适用场景

- 我不想让 YouTube 自动生成的章节干扰看视频
- 我习惯自己拖进度条，希望去掉自动章节

## 场景标签

 · 领域:浏览器工具/用户体验修复

## 证据(README 行号)

> L3: Removes YouTube's AI-generated video chapters. Chapters added by the creator are not changed.
> L9: YouTube now add AI-generated chapters to videos that did not have any. These chapters are not only not very informat
> L11: This script removes these chapters, so only videos where the chapters are created by the original video creator are

## 星数曲线

```mermaid
xychart-beta
    title "moocj/yt-remove-ai-chapters 星数(近 13 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-25", "2026-12-01"]
    y-axis "stars" 27 --> 44
    line [31, 32, 33, 32, 28, 37, 38, 39, 40, 41, 42, 43, 43]
```

2026-10-29 31 → 2026-12-01 43（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `829d7f9a24b1` · [字段定义](../../DATASET.md)*
