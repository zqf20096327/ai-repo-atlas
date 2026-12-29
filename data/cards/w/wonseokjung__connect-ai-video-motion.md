# wonseokjung/connect-ai-video-motion

⭐ 13 · JavaScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/wonseokjung/connect-ai-video-motion) · [官网](https://wonseokjung.github.io/connect-ai-video-motion/) · 个人维护

**给电商与知识类视频叠加动态图形的 AI 自动化工具包**

面向电商与知识内容创作者的视频动效工具包：基于 Remotion 运行，把 80 种动态图形（身体感知、文字、标签、图表、转场等）通过 plan.json 单行描述叠加到用户自己的视频上。默认图形避开人脸、身体与手部（每秒 15 次检测），定位机制在 macOS 用 Vision、其他平台自动切换 MediaPipe。通过 npx 命令向 Claude Code/Codex/Antigravity 等编程 agent 安装技能后可由 agent 驱动分析、规划、检查、渲染流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 80 种动效图形目录，每种对应一行 plan.json 描述
- 默认避让人脸/身体/手部（15 次/秒检测），不改原画面像素
- 统一层接入 Remotion 包、HyperFrames 块、Lottie 文件与自定义组件
- 提供 install-skill 命令向编程 agent 安装技能

## 适用场景

- 给自己的口播视频叠加动效字幕、图表与标签
- 用编程 agent 对话式驱动视频分析到渲染流程
- 电商或知识内容批量制作动效视频

## 场景标签

`视频生成` `图像视频处理` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Open source by CONNECT AI LAB · AI education for everyone.** An AI content automation agent for commerce and knowl
> L102: **It never changes a pixel of you.** By default every graphic avoids your face, your body and your hands (measured
> L123: You need Node.js 18 or newer. No Python. The ffmpeg inside Remotion is used.

## 星数曲线

```mermaid
xychart-beta
    title "wonseokjung/connect-ai-video-motion 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-07", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-29"]
    y-axis "stars" 6 --> 14
    line [7, 8, 9, 10, 11, 12, 13, 13]
```

2026-11-30 7 → 2026-12-29 13（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `444426c67e86` · [字段定义](../../DATASET.md)*
