# Misakago/langcore-live2d-studio

⭐ 3,842 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 个人维护 · 中文 README

**开源 WebGL2 Live2D 动画与本地面捕工作台，让角色跟随用户动作**

基于自研 WebGL2 引擎（banana-live2d-player，不依赖 Cubism SDK）的 Live2D 动画工作台：读取一张设定图经 Nano Banana 3 拆分为多层部件，WebGL2 负责网格变形，MediaPipe Face Landmarker 在本地追踪 52 项面部信号驱动眨眼、口型与转头，配 Physics3 多段摆锤物理。面向 Live2D 角色创作者与虚拟形象用户，提供浏览器版工作台、桌宠模式、AI 娘角色合集、角色胶囊投稿与基于 GitHub 仓库的去中心化扩展包体系。运行需 Node/pnpm，构建产物为零外部 CDN 的静态文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 SDK 自研 WebGL2 引擎：4×4 三次贝塞尔曲面变形、贝塞尔路径变形与统一前向运动学
- 纯本地隐私面捕：离线打包 MediaPipe Face Landmarker（ARKit 52）+ One-Euro 滤波 + 音频口型，默认隐藏摄像头画面
- 内置可复用 Agent Skill（nb3-live2d-studio），供 AI Coding Agent 按设定图端到端复现 Studio
- 通过 ?pkg=owner/repo 链接分享角色、配饰、主题包与沙箱插件，沙箱插件须经用户显式授权运行

## 适用场景

- 用摄像头驱动 Live2D 角色做面捕直播或虚拟形象展示
- 从一张角色设定图拆件并绑定为可动的 Live2D 模型
- 以桌宠模式在桌面常驻透明浮窗角色
- 通过 GitHub 仓库发布和分享自己的角色包与插件

## 场景标签

 · 领域:动画/虚拟形象工具

## 证据(README 行号)

> L131: 语核酱的 47 个图层由 Nano Banana 3 从一张设定图拆出。WebGL2 负责网格变形，MediaPipe 在本地追踪 52 项面部信号。
> L146: - **零 SDK 自研 WebGL2 2.5D 引擎**（`banana-live2d-player`）：不依赖闭源 Cubism SDK；实现 4×4 三次贝塞尔曲面变形（FFD）、1D 贝塞尔路径变形、`Body → Ne
> L148: - **纯本地隐私面捕**（`faceTracker.ts`）：离线打包 MediaPipe Face Landmarker（ARKit 52）+ 逐通道 One-Euro 自适应滤波 + 麦克风音频口型 + **隐私模式**（

## 星数曲线

```mermaid
xychart-beta
    title "Misakago/langcore-live2d-studio 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 349 --> 4159
    line [666, 2092, 2719, 2963, 3133, 3388, 3478, 3608, 3646, 3712, 3770, 3842]
```

2026-12-10 666 → 2026-12-22 3,842（+3,176）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `b774dda0dd7f` · [字段定义](../../DATASET.md)*
