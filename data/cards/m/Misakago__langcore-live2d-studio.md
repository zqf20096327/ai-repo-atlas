# Misakago/langcore-live2d-studio

⭐ 3,646 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 组织维护 · 中文 README

**开源 WebGL2 Live2D 工作台：本地面捕驱动二次元角色动画**

基于自研零 SDK WebGL2 引擎的 Live2D 动画与面部捕捉工作台：加载 47 层拆分角色，支持 Physics3 多段摆锤物理、MediaPipe ARKit 52 纯本地面捕与口型同步、桌宠透明浮窗、快照/造型导出与 SAR 闪卡。角色图层由 Nano Banana 3 从单张设定图拆出，仓库内置可复用的 Agent Skill 供 AI Coding Agent 端到端复现角色。纯前端静态产物可离线部署至 Cloudflare Workers。源码 AGPL-3.0，角色素材 CC BY-NC-ND 4.0。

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

- 零 SDK 自研 WebGL2 2.5D 引擎，不依赖闭源 Cubism SDK
- MediaPipe Face Landmarker 本地面捕（ARKit 52）+ One-Euro 滤波 + 隐私点云模式
- 内置 Agent Skill（SKILL.md）供 Claude Code/Cursor 等复现角色制作流程
- 去中心化扩展包体系：任意 GitHub 仓库经 ?pkg=owner/repo 分享角色与插件

## 适用场景

- 用摄像头驱动 Live2D 角色做直播或演示
- 从一张角色设定图拆层并复现为可交互 Live2D 角色
- 部署私有化的 Live2D 工作台并分享角色扩展包

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L133: 语核酱的 47 个图层由 Nano Banana 3 从一张设定图拆出。WebGL2 负责网格变形，MediaPipe 在本地追踪 52 项面部信号。
> L148: - **零 SDK 自研 WebGL2 2.5D 引擎**（`src/engine/`）：不依赖闭源 Cubism SDK；实现 4×4 三次贝塞尔曲面变形（FFD）、1D 贝塞尔路径变形、`Body → Neck → Head
> L150: - **纯本地隐私面捕**（`src/engine/faceTracker.ts`）：离线打包 MediaPipe Face Landmarker（ARKit 52）+ 逐通道 One-Euro 自适应滤波 + 麦克风音频口型 

## 星数曲线

```mermaid
xychart-beta
    title "Misakago/langcore-live2d-studio 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 368 --> 3944
    line [666, 2092, 2719, 2963, 3133, 3388, 3478, 3608, 3646]
```

2026-12-10 666 → 2026-12-19 3,646（+2,980）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `36787f27557f` · [字段定义](../../DATASET.md)*
