# Misakago/langcore-live2d-studio

⭐ 2,963 · TypeScript · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 组织维护 · 中文 README

**浏览器中的开源 Live2D 工作台：一张设定图拆层做会动的角色**

自研零 SDK WebGL2 2.5D 引擎的 Live2D 工作台，运行于桌面与移动端浏览器：角色由一张设定图经 Nano Banana 3 拆成 47 个图层，WebGL2 负责网格变形与 Physics3 物理摆动，MediaPipe 在本地追踪 ARKit 52 项面部信号驱动转头眨眼口型。支持全息卡/闪卡导出、Windows 透明桌宠浮窗、5 种界面语言、GitHub 仓库即插即用的角色与插件包体系，并内置可复用的 Agent Skill。源代码 AGPL-3.0，角色素材 CC BY-NC-ND 4.0，另有计划中的闭源商业引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Nano Banana 3 从设定图拆出 47 层部件并完成绑定
- 零 SDK 自研 WebGL2 引擎（FFD 变形、前向运动学、Physics3 物理摆锤）
- 纯本地 MediaPipe ARKit 52 面捕与隐私点云模式
- Agent Skill 支持任意设定图端到端复现为 Web Live2D Studio

## 适用场景

- 从一张角色设定图制作可在浏览器中面捕驱动的 Live2D 角色
- 给虚拟主播或桌宠接入本地隐私面捕与口型同步
- 通过 GitHub 仓库链接分享自制的角色包与插件
- 用 AI Coding Agent 按内置 Skill 复刻整套制作流程

## 场景标签

 · 领域:虚拟形象/图形工具

## 证据(README 行号)

> L128: 语核酱的 47 个图层由 Nano Banana 3 从一张设定图拆出。WebGL2 负责网格变形，MediaPipe 在本地追踪 52 项面部信号。
> L145: - **零 SDK 自研 WebGL2 2.5D 引擎**（`src/engine/`）：不依赖闭源 Cubism SDK；实现 4×4 三次贝塞尔曲面变形（FFD）、1D 贝塞尔路径变形、`Body → Neck → Head
> L147: - **纯本地隐私面捕**（`src/engine/faceTracker.ts`）：离线打包 MediaPipe Face Landmarker（ARKit 52）+ 逐通道 One-Euro 自适应滤波 + 麦克风音频口型 

## 星数曲线

```mermaid
xychart-beta
    title "Misakago/langcore-live2d-studio 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 437 --> 3192
    line [666, 2092, 2719, 2963]
```

2026-12-10 666 → 2026-12-14 2,963（+2,297）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `ce6f1a5cbdfe` · [字段定义](../../DATASET.md)*
