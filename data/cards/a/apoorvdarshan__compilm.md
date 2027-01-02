# apoorvdarshan/compilm

⭐ 8 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/apoorvdarshan/compilm) · [官网](https://compilm.com) · 个人维护

**AI 制作的短片工作室仓库：四部影片及其全部源码开源**

Compilm 是由 Apoorv Darshan 执导的短片工作室，影片全部由 AI 模型（Claude 系列、Blender、图像/视频/语音模型）以代码方式生成，原始影片连同代码、提示词和项目文件以开源形式发布，商业委托作品不公开。每部影片采用统一时间线机制，任一帧可独立渲染；声音来自 ElevenLabs，最终编码使用 ffmpeg。仓库含 films/（四部影片源码）、lab/（实验）与 site/（由 Cloudflare Worker 托管的静态网站，npm 脚本构建）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四部短片（…anyway、four、seed、satellite、blink）的代码、提示词与项目文件全部开源
- 影片由 Python 驱动 Blender 或 Three.js/GLSL 生成，无 .blend 文件依赖
- 统一时间线设计：任一帧可独立渲染
- 代码 MIT 许可、影片 CC BY 4.0 双许可发布

## 适用场景

- 查看 AI 生成影片的完整制作代码与提示词
- 从仓库重建、修改某部影片的渲染流程
- 了解 Blender-Python 与 Three.js 代码生成动画的做法

## 场景标签

 · 领域:影视/创意编程

## 证据(README 行号)

> L4: AI makes every Compilm film, with whatever gives the best result: code, Blender, AI image, video and voice models. E
> L50: - **AI does the making.** AI models write the code, build the sets and characters, and make the images, video, voic
> L46: Every film's sound comes from ElevenLabs, and ffmpeg makes the final encode. Each film's folder has a README that e

## 星数曲线

```mermaid
xychart-beta
    title "apoorvdarshan/compilm 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 9
    line [5, 6, 7, 8, 8]
```

2026-12-14 5 → 2027-01-02 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `9e08594ccbf1` · [字段定义](../../DATASET.md)*
