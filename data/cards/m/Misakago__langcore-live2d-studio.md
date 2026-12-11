# Misakago/langcore-live2d-studio

⭐ 666 · TypeScript · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 个人维护 · 中文 README

**浏览器端 Zero-SDK WebGL2 Live2D 工作室：单张立绘生成 47 层可驱动模型**

以浏览器原生 WebGL2 实现的 Live2D 工作室，将单张角色立绘经 Nano Banana 3 分解为 47 层像素对齐的 RGBA 图层，使用自研 4×4 三次贝塞尔 FFD、WebGL2 硬件模板遮罩与 Physics3 多摆链物理驱动。内含本地 MediaPipe ARKit 52 面部追踪（One-Euro 滤波、麦克风口型同步、隐私模式）、47 层缩放检查器、桌面/移动自适应与 5 语言界面。仓库附带可复用的 Agent Skill，供 AI 编码代理对新角色复现整套工作流；代码 AGPL-3.0、素材 CC BY-NC-ND 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单张角色立绘分解为 47 层像素对齐 RGBA 图层的 rig
- 零 SDK 依赖的 WebGL2 引擎：贝塞尔 FFD、硬件模板遮罩、正向运动学
- 100% 本地 MediaPipe ARKit 52 面部追踪与隐私模式
- 附 nb3-live2d-studio Agent Skill，供 Claude Code/Cursor 等代理复用工作流

## 适用场景

- 在浏览器中驱动 Live2D 角色做摄像头面部追踪直播或展示
- 逐层查看并导出 Live2D 模型的透明 RGBA 图层
- 让 AI 编码代理参照 Agent Skill 为新角色复刻整套 Live2D 制作流程

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L23: A zero-SDK, browser-native WebGL2 Live2D Studio featuring **LangCore (语核酱)** — decomposed from a single character s
> L55: This repository ships a complete, production-tested **Agent Skill** at `.agents/skills/nb3-live2d-studio/SKILL.md` 
> L69: npm install

## 星数曲线

```mermaid
xychart-beta
    title "Misakago/langcore-live2d-studio 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 665 --> 667
    line [666, 666]
```

2026-12-10 666 → 2026-12-11 666（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `1e2d1ec5db37` · [字段定义](../../DATASET.md)*
