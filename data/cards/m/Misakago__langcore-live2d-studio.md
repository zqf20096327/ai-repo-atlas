# Misakago/langcore-live2d-studio

⭐ 3,978 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 组织维护 · 中文 README

**给创作者的 Live2D 网页面捕动画工作台**

开源 WebGL2 工作台：从角色设定图经 Nano Banana 3 拆出图层，自研零 SDK 渲染引擎驱动网格变形与 Physics3 物理，MediaPipe 在浏览器本地完成 52 项面部追踪与口型同步，含隐私点云模式、桌宠透明浮窗、角色胶囊与 GitHub 扩展包体系。面向 Live2D 角色创作者与面捕使用者。内置 Agent Skill 供 AI Coding Agent 按清单复现角色制作流程。代码 AGPL-3.0，美术素材 CC BY-NC-ND 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯本地 MediaPipe ARKit 52 面捕 + One-Euro 滤波 + 音频口型，含隐私模式
- 零 SDK 自研 WebGL2 引擎（FFD 变形、前向运动学），不依赖 Cubism SDK
- 内置 Agent Skill（nb3-live2d-studio）供支持 Skill 的 AI Coding Agent 复现角色流程
- 去中心化 GitHub 扩展包：?pkg=owner/repo 分享角色/配饰/沙箱插件

## 适用场景

- 用摄像头驱动 Live2D 角色做直播或演示
- 从一张设定图拆件制作可动的 Web Live2D 角色
- 把做好的角色打包成链接分享或发布闪卡

## 场景标签

 · 领域:虚拟形象/动画工具

## 证据(README 行号)

> L131: 语核酱的 47 个图层由 Nano Banana 3 从一张设定图拆出。WebGL2 负责网格变形，MediaPipe 在本地追踪 52 项面部信号。
> L148: - **纯本地隐私面捕**（`faceTracker.ts`）：离线打包 MediaPipe Face Landmarker（ARKit 52）+ 逐通道 One-Euro 自适应滤波 + 麦克风音频口型 + **隐私模式**（
> L155: 本仓库内置了一套完整封装、经过实战验证的 **Agent Skill**：`.agents/skills/nb3-live2d-studio/SKILL.md`。任何支持 Skill 的 AI Coding Agent（如 An

## 星数曲线

```mermaid
xychart-beta
    title "Misakago/langcore-live2d-studio 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 335 --> 4309
    line [666, 2092, 2719, 2963, 3133, 3388, 3478, 3608, 3646, 3712, 3770, 3842, 3903, 3978]
```

2026-12-10 666 → 2026-12-24 3,978（+3,312）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `326521b27bbe` · [字段定义](../../DATASET.md)*
