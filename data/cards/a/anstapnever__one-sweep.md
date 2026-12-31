# anstapnever/one-sweep

⭐ 29 · JavaScript · MIT · 推送 2026-11-09 · [GitHub](https://github.com/anstapnever/one-sweep) · 个人维护 · 中文 README

**全代码生成的 78 秒动漫短片：水豚清洁工对战外星军阀**

一部 78 秒（1920×1080、24fps）的动漫短片，声明每一帧均由代码生成，未使用视频或图像模型。渲染基于 three.js/WebGL2，通过阴影、MRT 主通道、Kuwahara 背景笔触、描边、大气、泛光等多个全屏通道模拟赛璐璐动画效果；31 个镜头共享一份地图与时钟。制作过程记录为在 Claude Code 中由导演会话与并行 agent 团队分工完成，附带 QA 工具检查穿模、滑步与镜头抖动，音频由 Python 代码混音管弦乐采样生成。运行需 Node 18+、Chrome、ffmpeg 与 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- three.js/WebGL2 多通道渲染模拟赛璐璐+彩绘背景风格
- 31 个镜头共享同一地图与时钟（src/layout.js、src/shots.js）
- QA 工具链检查穿模、滑脚、镜头抖动与物件闪现
- 制作方式：Claude Code 中导演会话+并行 agent 团队分工

## 适用场景

- 在浏览器工作台中逐帧浏览/播放这段动画短片
- 参考其代码生成动画的制作流程与仓库结构
- 复用其 three.js 渲染通道链做卡通风格渲染实验

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: A 78-second anime short where every frame is made by code: no video model, no image model, no hand-drawn frames.
> L53: One director session and parallel agent teams in Claude Code, working from a shared contract

## 星数曲线

```mermaid
xychart-beta
    title "anstapnever/one-sweep 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-27", "2026-12-31"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-12-24 28 → 2026-12-31 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1027a6e7a92b` · [字段定义](../../DATASET.md)*
