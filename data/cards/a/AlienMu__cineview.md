# AlienMu/cineview

⭐ 20 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/AlienMu/cineview) · [官网](https://cineview.pages.dev) · 个人维护 · 中文 README

**面向落地页开发的滚动时间轴 Web Components 框架，附 AI 设计技能**

Cineview 是一个纯 HTML 的落地页与交互演示框架：页面由若干 cv-scene 场景组成，每个场景有独立时间轴，读者通过滚动或手指拖动推进时间，元素用 fx、duration、after 等属性声明在时间轴上的位置。无运行时依赖，可在纯 HTML 或 React 等框架页面中使用；支持逐帧跟随滚动的视频、可中断可回退的手势、无闪烁首屏与 reduced-motion。附带一个设计技能（skills/cineview-design），供 AI 助手在写页面前先与用户确认分镜。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 场景+时间轴模型：滚动或拖动驱动，1 ms/像素的 held scene，可反向回退
- fx 预设（rise/wipe/focus/reveal/draw/count/duotone 等）可逗号组合
- cv-video 逐帧正反向播放视频跟随时间轴；reduced-motion 与 cv-pause 可访问性支持
- 附带 AI 设计技能与 llms.txt 阅读索引、41 个设计参考

## 适用场景

- 用原生 HTML 快速搭建带滚动动画的产品落地页
- 制作交互式演示页面（手机拖动翻页/桌面滚动）
- 让 Claude Code 等 AI 助手按分镜流程协作生成页面

## 场景标签

 · 领域:前端开发/落地页框架

## 证据(README 行号)

> L7:  A landing-page framework in plain HTML: scenes with their own timelines, moved by the reader's scroll or finger.
> L61: Cineview is written so that an AI assistant can plan and build pages with it. Start from llms.txt, the reading inde
> L70: `skills/cineview-design` has an AI assistant plan the page with you before building it. It asks first which devices

## 星数曲线

```mermaid
xychart-beta
    title "AlienMu/cineview 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a75c3419a109` · [字段定义](../../DATASET.md)*
