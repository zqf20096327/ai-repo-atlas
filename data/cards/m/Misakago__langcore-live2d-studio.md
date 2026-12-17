# Misakago/langcore-live2d-studio

⭐ 3,608 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 组织维护 · 中文 README

**给创作者的开源 WebGL2 Live2D 动画与本地面捕工作台**

以 WebGL2 自研 2.5D 引擎驱动的 Live2D 工作台：从一张设定图经 Nano Banana 3 拆出 47 个图层，浏览器内实现网格变形、耦合摆锤物理与二次元渲染；本地打包 MediaPipe Face Landmarker 追踪 ARKit 52 项面部信号并支持音频口型，附隐私模式、桌宠浮窗、快照与造型导出。附 Agent Skill 供 AI Coding Agent 端到端复刻角色工作台，扩展角色包经 GitHub 仓库链接分发。源码 AGPL-3.0，角色素材 CC BY-NC-ND 4.0。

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

- 零 SDK 自研 WebGL2 引擎：贝塞尔曲面变形与 Body→Neck→Head 前向运动学
- 纯本地 MediaPipe 面捕（ARKit 52）+ One-Euro 滤波 + 麦克风口型，默认隐私模式
- Nano Banana 3 四轮拆件流程与内置 Agent Skill（SKILL.md，6 阶段）
- 去中心化扩展包：任何公开 GitHub 仓库经 ?pkg=owner/repo 分发角色与沙箱插件

## 适用场景

- 打开摄像头用面捕驱动 Live2D 角色做直播或演示
- 从一张角色设定图复刻一个可部署的 Web Live2D 工作台
- 通过 GitHub 仓库分享自制角色包与互动插件

## 场景标签

 · 领域:虚拟形象/动画工具

## 证据(README 行号)

> L123: 语核酱的 47 个图层由 Nano Banana 3 从一张设定图拆出。WebGL2 负责网格变形，MediaPipe 在本地追踪 52 项面部信号。
> L140: - **纯本地隐私面捕**（`src/engine/faceTracker.ts`）：离线打包 MediaPipe Face Landmarker（ARKit 52）+ 逐通道 One-Euro 自适应滤波 + 麦克风音频口型 
> L147: 本仓库内置了一套完整封装、经过实战验证的 **Agent Skill**：`.agents/skills/nb3-live2d-studio/SKILL.md`。任何支持 Skill 的 AI Coding Agent（如 An

## 星数曲线

```mermaid
xychart-beta
    title "Misakago/langcore-live2d-studio 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 385 --> 3759
    line [666, 2092, 2719, 2963, 3133, 3388, 3478]
```

2026-12-10 666 → 2026-12-17 3,478（+2,812）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `eb2d75e7e516` · [字段定义](../../DATASET.md)*
