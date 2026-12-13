# Misakago/langcore-live2d-studio

⭐ 2,719 · TypeScript · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 组织维护 · 中文 README

**面向创作者的零 SDK WebGL2 Live2D 角色工作台，支持本地面捕**

浏览器端 Live2D 工作台：自研 WebGL2 2.5D 引擎实现贝塞尔曲面变形、Physics3 物理与 MediaPipe 本地 52 项 ARKit 面部追踪，附带透明桌宠浮窗、5 语言 UI 与移动端适配。角色层可由 Nano Banana 3 从一张设定图拆出 47 个图层（也可手绘拆件）。内置可复用 Agent Skill 供 AI Coding Agent 按 6 阶段流程复现整套 Studio。代码 AGPL-3.0，立绘素材 CC BY-NC-ND 4.0，商业授权需联系维护者。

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

- 零 SDK 自研 WebGL2 引擎（FFD 变形、FK 前向运动学、二次元渲染约定）
- 纯本地 MediaPipe Face Landmarker 面捕（ARKit 52）+ 隐私点云模式
- Physics3 多段摆锤物理驱动发丝、猫耳、裙摆与飘带
- 内置 Agent Skill（SKILL.md），可被 Claude Code/Cursor 等读取复现

## 适用场景

- 把一张角色设定图端到端做成网页 Live2D 角色
- 本地面捕驱动的虚拟形象直播或桌宠
- 通过 GitHub 扩展包分享自制角色与表情插件

## 场景标签

 · 领域:虚拟形象/创意工具

## 证据(README 行号)

> L94: - **零 SDK 自研 WebGL2 2.5D 引擎**（`src/engine/`）：不依赖闭源 Cubism SDK；实现 4×4 三次贝塞尔曲面变形（FFD）、1D 贝塞尔路径变形、`Body → Neck → Head`
> L96: - **纯本地隐私面捕**（`src/engine/faceTracker.ts`）：离线打包 MediaPipe Face Landmarker（ARKit 52）+ 逐通道 One-Euro 自适应滤波 + 麦克风音频口型 +
> L103: 本仓库内置了一套完整封装、经过实战验证的 **Agent Skill**：`.agents/skills/nb3-live2d-studio/SKILL.md`。任何支持 Skill 的 AI Coding Agent（如 An

## 星数曲线

```mermaid
xychart-beta
    title "Misakago/langcore-live2d-studio 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 461 --> 2924
    line [666, 2092, 2719]
```

2026-12-10 666 → 2026-12-13 2,719（+2,053）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `8cd02f0393ab` · [字段定义](../../DATASET.md)*
