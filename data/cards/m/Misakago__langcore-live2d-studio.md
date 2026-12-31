# Misakago/langcore-live2d-studio

⭐ 4,290 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 组织维护 · 中文 README

**开源 WebGL2 Live2D 动画与本地面捕工作台，面向 VTuber 与角色创作者**

基于自研零 SDK WebGL2 引擎的 Live2D 网页工作台：支持角色切换、表情与图层参数编辑、Physics3 物理摆锤、MediaPipe 本地面部追踪（ARKit 52）与麦克风口型同步，含桌宠透明浮窗模式。角色图层可由 Nano Banana 3 从一张设定图四轮拆件生成；仓库内置 Agent Skill（SKILL.md）供 AI Coding Agent 端到端复刻工作台，并支持通过 GitHub 仓库以 ?pkg= 链接分发角色与插件包。源码 AGPL-3.0，美术素材 CC BY-NC-ND 4.0。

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

- 纯本地 MediaPipe Face Landmarker（ARKit 52）面捕与麦克风口型，默认隐私模式
- 零 SDK 自研 WebGL2 2.5D 引擎，不依赖闭源 Cubism SDK
- 内置 Agent Skill，可被 Claude Code、Cursor 等 Agent 读取复现角色制作流程
- 去中心化扩展包体系：任意公开 GitHub 仓库经 ?pkg= 一键加载角色/配饰/插件

## 适用场景

- 用摄像头驱动 Live2D 角色做虚拟主播面捕
- 从一张立绘生成可动的分层 Live2D 角色模型
- 制作与分享桌宠透明浮窗角色
- 让 AI Coding Agent 按 SKILL.md 批量复刻角色工作台

## 场景标签

`编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L150: - **零 SDK 自研 WebGL2 2.5D 引擎**（`banana-live2d-player`）：不依赖闭源 Cubism SDK；实现 4×4 三次贝塞尔曲面变形（FFD）、1D 贝塞尔路径变形、`Body → Ne
> L152: - **纯本地隐私面捕**（`faceTracker.ts`）：离线打包 MediaPipe Face Landmarker（ARKit 52）+ 逐通道 One-Euro 自适应滤波 + 麦克风音频口型 + **隐私模式**（
> L159: 本仓库内置了一套完整封装、经过实战验证的 **Agent Skill**：`.agents/skills/nb3-live2d-studio/SKILL.md`。任何支持 Skill 的 AI Coding Agent（如 An

## 星数曲线

```mermaid
xychart-beta
    title "Misakago/langcore-live2d-studio 星数(近 20 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 304 --> 4652
    line [666, 2092, 2719, 2963, 3133, 3388, 3478, 3608, 3646, 3712, 3770, 3842, 3903, 3978, 4021, 4063, 4112, 4148, 4234, 4290]
```

2026-12-10 666 → 2026-12-31 4,290（+3,624）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `6c5ae8b6f1de` · [字段定义](../../DATASET.md)*
