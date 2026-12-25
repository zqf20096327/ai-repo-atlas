# Misakago/langcore-live2d-studio

⭐ 4,021 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 组织维护 · 中文 README

**开源 WebGL2 Live2D 动画与本地面捕工作台**

基于自研 WebGL2 引擎（不依赖 Cubism SDK）的 Live2D 工作台：支持角色切换、表情/口型/参数编辑、物理摆锤模拟、快照与造型导出、分享链接还原；面捕使用本地打包的 MediaPipe Face Landmarker（ARKit 52）追踪 52 项面部信号并驱动模型，默认开启隐私点云模式；提供 Windows 桌宠透明浮窗、5 语言切换与移动端适配。角色分层图可由 Nano Banana 3 从一张设定图拆出，仓库附带可复用的 Agent Skill 供 AI Coding Agent 端到端复现工作台。源码 AGPL-3.0，角色素材 CC BY-NC-ND。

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

- 零 SDK 自研 WebGL2 2.5D 引擎与 Physics3 多段摆锤物理
- 纯本地 MediaPipe ARKit 52 面捕 + One-Euro 滤波，隐私模式默认开启
- Nano Banana 3 从一张设定图拆出 47 层角色部件
- 内置 Agent Skill，可被 Claude Code/Cursor 等读取复现
- 去中心化 GitHub 扩展包体系（?pkg=owner/repo）与沙箱插件

## 适用场景

- 开摄像头让 Live2D 角色跟随自己的头部转动、眨眼和口型
- 从一张立绘生成可动的分层 Live2D 角色并导入工作台
- 把角色抠出为 Windows 透明桌宠浮窗
- 通过 GitHub 仓库分享自制角色包、配饰与插件

## 场景标签

`人脸识别` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L22: 一张设定图，47 个图层。打开摄像头，试试转头、眨眼和微笑，让语核酱跟着你动。
> L135: 语核酱的 47 个图层由 Nano Banana 3 从一张设定图拆出。WebGL2 负责网格变形，MediaPipe 在本地追踪 52 项面部信号。
> L152: - **纯本地隐私面捕**（`faceTracker.ts`）：离线打包 MediaPipe Face Landmarker（ARKit 52）+ 逐通道 One-Euro 自适应滤波 + 麦克风音频口型 + **隐私模式**（

## 星数曲线

```mermaid
xychart-beta
    title "Misakago/langcore-live2d-studio 星数(近 15 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 331 --> 4356
    line [666, 2092, 2719, 2963, 3133, 3388, 3478, 3608, 3646, 3712, 3770, 3842, 3903, 3978, 4021]
```

2026-12-10 666 → 2026-12-25 4,021（+3,355）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f06f0afad196` · [字段定义](../../DATASET.md)*
