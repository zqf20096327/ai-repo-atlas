# Misakago/langcore-live2d-studio

⭐ 3,712 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 组织维护 · 中文 README

**开源 WebGL2 Live2D 动画与本地面捕工作台，从设定图生成可动角色**

基于自研 WebGL2 引擎（不依赖 Cubism SDK）的 Live2D 工作台：提供 4×4 贝塞尔曲面变形、Physics3 耦合摆锤物理、MediaPipe ARKit 52 纯本地面部追踪与麦克风口型同步，支持桌宠透明浮窗、移动端触控与 5 语言界面。角色图层可用 Nano Banana 3 从单张设定图拆分（示例角色为 47 层），仓库内置可复用的 Agent Skill 供 AI Coding Agent 端到端复现流程。源码 AGPL-3.0，立绘与模型素材 CC BY-NC-ND 4.0。支持 pnpm 本地运行与 Cloudflare Workers 部署。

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

- 零 SDK 自研 WebGL2 引擎：FFD 曲面变形与前向运动学
- 纯本地 MediaPipe ARKit 52 面捕 + One-Euro 滤波 + 隐私模式
- 内置 Agent Skill（SKILL.md）支持 AI Coding Agent 复现角色流程
- 通过 ?pkg=owner/repo 加载 GitHub 仓库扩展角色与插件

## 适用场景

- 从一张角色设定图拆层并绑定成可动 Live2D 角色
- 本地摄像头面捕驱动虚拟形象直播或录制
- 以桌宠模式在桌面显示跟随鼠标的 Live2D 角色

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L133: 语核酱的 47 个图层由 Nano Banana 3 从一张设定图拆出。WebGL2 负责网格变形，MediaPipe 在本地追踪 52 项面部信号。
> L150: - **纯本地隐私面捕**（`src/engine/faceTracker.ts`）：离线打包 MediaPipe Face Landmarker（ARKit 52）+ 逐通道 One-Euro 自适应滤波 + 麦克风音频口型 
> L152: - **真·透明桌面浮窗（桌宠模式）**（本地开发可用）：在 `pnpm run dev` 启动后点击顶部工具栏「桌宠」按钮，即可将当前角色（含自行导入的 Live2D 角色）抠出为无边框透明置顶桌宠，支持透明区像素级穿透、`C

## 星数曲线

```mermaid
xychart-beta
    title "Misakago/langcore-live2d-studio 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 362 --> 4016
    line [666, 2092, 2719, 2963, 3133, 3388, 3478, 3608, 3646, 3712]
```

2026-12-10 666 → 2026-12-20 3,712（+3,046）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e86a90a08bf5` · [字段定义](../../DATASET.md)*
