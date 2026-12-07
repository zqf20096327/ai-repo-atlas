# pwillia7/sorant

⭐ 47 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/pwillia7/sorant) · [官网](https://sorant.dev) · 个人维护

**自有 ComfyUI 的视频/音乐/图片生成 Web 前端**

为已部署 ComfyUI 的用户提供 Web 界面：输入提示词、可选附图，由本地 GPU 上的 MiniMax H3 系列模型渲染视频（文生视频、图生视频、参考生视频、重混、角色替换、续写、音乐视频、多场景视频），并支持文生图（H3 Image）、音乐生成（Music 3）、RTX/SeedVR2 超分与 Voice swap（Seed-VC/Vevo2）。应用本身无模型权重、无数据库，可部署到 Vercel 或本地运行（Node 20.9+/pnpm）；提供编码代理引导安装（docs/agent-setup.md）与手动 pnpm 流程，队列任务在断开后继续运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七种视频工作流（MiniMax H3）+ 文生图/音乐/超分/换声
- 提示词由语言模型改写，可在本地 ComfyUI 机器上免账号运行
- 队列任务后台续跑，历史记录可重放/重跑/转交其他工作流
- 提供面向编码代理的安装 runbook（CLAUDE.md/AGENTS.md）

## 适用场景

- 在自己的 GPU 上跑文本/图片生成视频，不经第三方托管
- 把照片中的人物替换进已有视频片段
- 根据一首歌的节拍生成完整音乐视频
- 将视频配音替换为他人声线并保持口型同步

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: A web front end for making video and music on **your own ComfyUI**. Type a
> L85: It is only a front end: no model weights, no database, nothing expensive.
> L91: |**GPU (VRAM)**|NVIDIA. **12 GB** minimum, **24 GB** recommended. 24 GB runs everything at full size (tested, RTX 3

## 星数曲线

```mermaid
xychart-beta
    title "pwillia7/sorant 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 12 --> 50
    line [15, 18, 20, 21, 25, 28, 29, 30, 36, 38, 39, 46, 47, 47]
```

2026-11-07 15 → 2026-12-07 47（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `38d64b2e04f9` · [字段定义](../../DATASET.md)*
