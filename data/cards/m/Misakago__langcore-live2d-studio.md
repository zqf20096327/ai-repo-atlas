# Misakago/langcore-live2d-studio

⭐ 4,063 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 个人维护 · 中文 README

**面向 VTuber/创作者的 WebGL2 Live2D 动画与本地面捕工作台**

一个零 SDK 的 WebGL2 2.5D Live2D 工作台：用 Nano Banana 3 从单张设定图拆出最多 47 层部件，自研引擎实现贝塞尔曲面变形、前向运动学与 Physics3 多段摆锤物理；MediaPipe Face Landmarker（ARKit 52）在浏览器本地完成面部追踪与音频口型，含隐私点云模式、桌宠透明浮窗、快照与造型导出。支持 GitHub 仓库即扩展包（?pkg=）与沙箱插件体系。AGPL-3.0 源码、素材 CC BY-NC-ND 4.0；桌面浮窗需本地开发模式运行。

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

- 零 Cubism SDK 的自研 WebGL2 引擎（FFD 变形、Body→Neck→Head 前向运动学）
- 纯本地 MediaPipe ARKit 52 面捕 + 音频口型，隐私模式默认开启
- Nano Banana 3 四轮拆件流程，单图拆出最多 47 层部件
- GitHub 仓库作为去中心化扩展源：角色/配饰/主题包/沙箱插件

## 适用场景

- 打开摄像头做本地面部捕捉，驱动 Live2D 角色口型与动作
- 从一张角色设定图复现可交互的 Web Live2D 模型
- 桌面端把角色抠出为无边框透明桌宠浮窗
- 通过 GitHub 仓库分享自制角色包与互动插件

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L135: 语核酱的 47 个图层由 Nano Banana 3 从一张设定图拆出。WebGL2 负责网格变形，MediaPipe 在本地追踪 52 项面部信号。
> L152: - **纯本地隐私面捕**（`faceTracker.ts`）：离线打包 MediaPipe Face Landmarker（ARKit 52）+ 逐通道 One-Euro 自适应滤波 + 麦克风音频口型 + **隐私模式**（
> L159: 本仓库内置了一套完整封装、经过实战验证的 **Agent Skill**：`.agents/skills/nb3-live2d-studio/SKILL.md`。任何支持 Skill 的 AI Coding Agent（如 An

## 星数曲线

```mermaid
xychart-beta
    title "Misakago/langcore-live2d-studio 星数(近 16 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 327 --> 4402
    line [666, 2092, 2719, 2963, 3133, 3388, 3478, 3608, 3646, 3712, 3770, 3842, 3903, 3978, 4021, 4063]
```

2026-12-10 666 → 2026-12-26 4,063（+3,397）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `be53746c1f1a` · [字段定义](../../DATASET.md)*
