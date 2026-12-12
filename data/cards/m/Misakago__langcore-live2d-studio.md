# Misakago/langcore-live2d-studio

⭐ 2,092 · TypeScript · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 个人维护 · 中文 README

**浏览器端 Zero-SDK Live2D 工作室：角色立绘拆层生成可交互模型**

以 LangCore（语核酱）角色为核心的浏览器 WebGL2 Live2D 工作室：单张角色设定图经 Nano Banana 3 拆分为 47 层像素对齐 RGBA 图层，引擎自实现贝塞尔 FFD、硬件模板遮罩与 Physics3 物理，另有 MediaPipe ARKit 52 本地面部追踪、透明桌宠模式与 5 语言 UI。仓库附可复用的 Agent Skill，供 AI 编码代理复刻整套制作流程。代码 AGPL-3.0，素材 CC BY-NC-ND 4.0。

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

- 47 层角色拆层 rig：多层眼部/嘴部结构与 Physics3 多摆链物理
- Zero-SDK WebGL2 引擎，不依赖闭源 Cubism SDK
- 100% 本地 MediaPipe ARKit 52 面部追踪与麦克风口型同步，默认隐私模式
- 随仓库提供 nb3-live2d-studio Agent Skill 供 AI 编码代理复用

## 适用场景

- 从单张角色设定图制作可交互的 Live2D 模型
- 用摄像头面部驱动虚拟形象进行直播或展示
- 以透明桌宠形式在桌面常驻展示 Live2D 角色
- 让 AI 编码代理按 SKILL.md 为新角色复刻制作流程

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L131: - **Zero-SDK WebGL2 2.5D Engine** (`src/engine/`): No closed-source Cubism SDK dependency. Features 4×4 Cubic Bézi
> L133: - **100% Local Privacy Face Tracking** (`src/engine/faceTracker.ts`): Bundled MediaPipe Face Landmarker (ARKit 52)
> L140: This repository ships a complete, production-tested **Agent Skill** at `.agents/skills/nb3-live2d-studio/SKILL.md`

## 星数曲线

```mermaid
xychart-beta
    title "Misakago/langcore-live2d-studio 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 524 --> 2234
    line [666, 2092]
```

2026-12-10 666 → 2026-12-12 2,092（+1,426）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `01d1567e6461` · [字段定义](../../DATASET.md)*
