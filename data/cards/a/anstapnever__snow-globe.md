# anstapnever/snow-globe

⭐ 5 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/anstapnever/snow-globe) · 个人维护

**用代码生成的 30 秒动画短片及其完整提示词**

一部 30 秒动画短片项目：全部画面与声音由 Python 与 Blender（Cycles）代码生成，不使用视频或图像模型。仓库提供完整的 Opus 5.6 提示词（PROMPT.md）、Blender 源码与成片；所有元素为时间的纯函数，帧可任意顺序渲染、支持中断续渲。运行需 Blender 5.2、Python 3.11+、ffmpeg 和 GPU。使用者可修改提示词中的故事、主角与镜头三部分来生成自己的影片。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供完整提示词（PROMPT.md），可修改故事/主角/镜头三部分复用
- 全部画面与声音由约 3,600 行 Python 与 Blender Cycles 代码生成
- 所有元素为时间的纯函数，支持乱序渲染与中断续渲
- 附带渲染、成片、检查等 6 个工具脚本

## 适用场景

- 按提示词在 Claude Code 中生成自己的代码动画短片
- 学习用 Blender Python 脚本构建毛发、场景与点云雪景
- 研究无视频/图像模型的程序化动画与音频合成流程

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Every shot, every move and every sound is made with code, without video or image models.
> L37: 2. Open Opus 5.6 in Claude Code in an empty folder.

## 星数曲线

```mermaid
xychart-beta
    title "anstapnever/snow-globe 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-25 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `cb3340567696` · [字段定义](../../DATASET.md)*
