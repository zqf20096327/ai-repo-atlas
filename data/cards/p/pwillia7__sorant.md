# pwillia7/sorant

⭐ 49 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/pwillia7/sorant) · [官网](https://sorant.dev) · 个人维护

**自托管 ComfyUI 的视频/音乐/图片生成 Web 前端**

为已有 ComfyUI 的用户提供网页界面，在自有 GPU 上生成视频、图片与音乐。提供 7 种视频工作流（文生视频、图生视频、参考生成、角色替换、续写、音乐视频、多场景视频），及文生图片、换声、基于 RTX 视频超分或 SeedVR2 的放大。提示词由语言模型重写为 MiniMax H3 训练格式，可在本地 GPU 或托管模型运行，也可关闭。应用本身无模型权重与数据库，可本地运行或部署到 Vercel，渲染保留在用户机器。要求 NVIDIA GPU（12 GB 起，推荐 24 GB）、ComfyUI 0.45+ 与八个自定义节点包。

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

- 7 种视频工作流（含角色替换、音乐视频、多场景视频），每条视频带生成配乐
- 提示词经语言模型重写为 MiniMax H3 训练格式，可用本地模型免账号运行
- 换声工作流保留词语时序以维持口型匹配，支持电话录音修复
- 编码代理驱动的安装与更新流程（docs/agent-setup.md 运行手册）

## 适用场景

- 用自己的 GPU 在网页上做文本/图片生成视频
- 把图片中的人物替换进已有视频片段并保持口型
- 从一首歌的节拍自动分镜生成音乐视频
- 对已生成的片段做超分放大到 1080p 或 4K

## 场景标签

`视频生成` `图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: A web front end for making video and music on **your own ComfyUI**. Type a
> L17: Seven video workflows on MiniMax H3, each producing a clip with a generated
> L91: |**GPU (VRAM)**|NVIDIA. **12 GB** minimum, **24 GB** recommended. 24 GB runs everything at full size (tested, RTX 3

## 星数曲线

```mermaid
xychart-beta
    title "pwillia7/sorant 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-31", "2027-01-01"]
    y-axis "stars" 37 --> 50
    line [38, 39, 46, 47, 49, 49]
```

2026-12-02 38 → 2027-01-01 49（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `9a43980a7652` · [字段定义](../../DATASET.md)*
