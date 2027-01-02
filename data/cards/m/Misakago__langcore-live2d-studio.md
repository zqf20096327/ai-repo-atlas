# Misakago/langcore-live2d-studio

⭐ 4,342 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 个人维护 · 中文 README

**给虚拟主播与创作者的开源 Live2D 网页面捕动画工作台**

基于自研 WebGL2 引擎的 Live2D 动画与本地面捕工作台：内置 47 层拆件角色语核酱，支持摄像头面捕（MediaPipe ARKit 52 + One-Euro 滤波，本地运行）、麦克风口型、物理摆锤、桌宠透明浮窗、快照与造型导出。提供 Agent Skill 与四轮拆件流程，用 Nano Banana 3 将单张设定图拆为多图层并打包成可导入的角色包；另支持通过 GitHub 仓库分发角色与插件扩展包。源码 AGPL-3.0，素材 CC BY-NC-ND 4.0。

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

- 纯本地 MediaPipe ARKit 52 面捕与麦克风口型，含隐私点云模式
- 零 SDK 自研 WebGL2 引擎，不依赖 Cubism SDK
- 附带 Agent Skill：将一张设定图端到端复现为 Web Live2D Studio
- 通过 GitHub 仓库以 ?pkg=owner/repo 链接分发角色、配饰与沙箱插件

## 适用场景

- 开摄像头做本地面部捕捉，驱动 Live2D 角色直播或录视频
- 用 AI 把一张角色立绘拆成多图层并打包成 Live2D 角色包
- 给自己的角色建一个仓库，通过链接分享给他人加载
- 把角色抠成透明桌宠浮窗挂在桌面上

## 场景标签

`人脸识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L23: 一张设定图，47 个图层。打开摄像头，试试转头、眨眼和微笑，让语核酱跟着你动。
> L154: - **纯本地隐私面捕**（`faceTracker.ts`）：离线打包 MediaPipe Face Landmarker（ARKit 52）+ 逐通道 One-Euro 自适应滤波 + 麦克风音频口型 + **隐私模式**（
> L161: 本仓库内置了一套完整封装、经过实战验证的 **Agent Skill**：`.agents/skills/nb3-live2d-studio/SKILL.md`。任何支持 Skill 的 AI Coding Agent（如 An

## 星数曲线

```mermaid
xychart-beta
    title "Misakago/langcore-live2d-studio 星数(近 22 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 302 --> 4673
    line [666, 2092, 2719, 2963, 3133, 3388, 3478, 3608, 3646, 3712, 3770, 3842, 3903, 3978, 4021, 4063, 4112, 4148, 4234, 4290, 4309, 4309]
```

2026-12-10 666 → 2027-01-02 4,309（+3,643）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `0f29ac477a3d` · [字段定义](../../DATASET.md)*
