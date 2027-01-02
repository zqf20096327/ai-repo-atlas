# Misakago/langcore-live2d-studio

⭐ 4,309 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 个人维护 · 中文 README

**给 VTuber/角色创作者的 WebGL2 Live2D 动画与本地面捕工作台**

基于自研 WebGL2 引擎（不依赖 Cubism SDK）的开源 Live2D 工作台：读取单张设定图后由 Nano Banana 3 拆分为多层部件，WebGL2 网格变形与 Physics3 摆锤物理驱动动画；MediaPipe Face Landmarker 在浏览器本地追踪 ARKit 52 面部信号并驱动口型。支持桌面/移动端工作台、桌宠模式、角色包导入导出、GitHub 扩展包体系与多语言界面。以 pnpm 构建，可部署到 Cloudflare Workers。注意：README 警告第三方 Windows 安装包疑似含恶意软件。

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
- 纯本地 MediaPipe 面捕（ARKit 52）+ 音频口型，带隐私点云模式
- Agent Skill 封装：AI Coding Agent 可按清单从设定图复现 Studio
- GitHub 仓库即扩展源：角色/配饰/插件经 ?pkg=owner/repo 分享

## 适用场景

- 用摄像头驱动 Live2D 角色做直播或演示
- 从一张立绘拆件并制作可导入的角色包
- 为社区角色搭建分享型 Live2D 展示站点

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L135: 语核酱的 47 个图层由 Nano Banana 3 从一张设定图拆出。WebGL2 负责网格变形，MediaPipe 在本地追踪 52 项面部信号。
> L152: - **零 SDK 自研 WebGL2 2.5D 引擎**（`banana-live2d-player`）：不依赖闭源 Cubism SDK；实现 4×4 三次贝塞尔曲面变形（FFD）、1D 贝塞尔路径变形、`Body → Ne
> L154: - **纯本地隐私面捕**（`faceTracker.ts`）：离线打包 MediaPipe Face Landmarker（ARKit 52）+ 逐通道 One-Euro 自适应滤波 + 麦克风音频口型 + **隐私模式**（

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `cf83a42d7118` · [字段定义](../../DATASET.md)*
