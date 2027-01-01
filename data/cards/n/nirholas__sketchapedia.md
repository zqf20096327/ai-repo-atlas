# nirholas/sketchapedia

⭐ 13 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/nirholas/sketchapedia) · [官网](https://nirholas.github.io/sketchapedia/) · 个人维护

**面向开发者的生成式模型渲染 UI SDK（实验阶段）**

实验性 TypeScript monorepo，提出 Model-as-a-Renderer 架构：LLM 生成布局与 hitmap，FLUX+ControlNet 渲染关键帧，LTX-Video 渲染转场并绘制到 canvas；其上叠加不可见的真实 DOM 元素层（input/button/ARIA），由浏览器平台处理输入、IME、密码管理器与屏幕Reader 可达性。目前多数包为脚手架占位，仅有 Florence-2/Grounding DINO 视觉服务、JWT 校验等少量代码落地，未发布 npm，许可证为 All rights reserved 且与子包 Apache-2.0 声明矛盾。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 像素层+不可见 DOM 覆盖层的双层 MaaR 架构
- Florence-2 与 Grounding DINO 服务用于校正 LLM 生成的 hitmap
- 帧内容寻址并 CDN 缓存，仅在新增状态转移时消耗 GPU
- 提供 AGENTS.md 与 llms.txt 供编码 agent 读取仓库上下文

## 适用场景

- 构建非矩形、流体形态的 AI 渲染界面原型
- 研究生成式模型作为 UI 渲染器的架构方案
- 在图像化 UI 上保留键盘导航与屏幕Reader 可达性

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Sketchapedia is an experimental TypeScript monorepo for a *Model-as-a-Renderer* (MaaR) SDK: a generative image and v
> L66: The build plan names an LLM for layout and hitmap generation, FLUX with ControlNet for keyframes, LTX-Video for tra

## 星数曲线

```mermaid
xychart-beta
    title "nirholas/sketchapedia 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `8f263def12ec` · [字段定义](../../DATASET.md)*
