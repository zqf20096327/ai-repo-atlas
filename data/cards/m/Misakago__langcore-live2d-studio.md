# Misakago/langcore-live2d-studio

⭐ 4,148 · TypeScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 组织维护 · 中文 README

**开源 WebGL2 Live2D 动画与摄像头本地面捕工作台**

基于自研 WebGL2 引擎的 Live2D 工作台：渲染分层角色，通过 MediaPipe 在浏览器本地追踪 52 项 ARKit 面部信号驱动口型与表情，支持角色胶囊切换、桌宠透明浮窗、快照与造型导出、SAR 闪卡，以及通过 ?pkg= 链接加载 GitHub 上的第三方角色与插件包。内置 Agent Skill 供 AI Coding Agent 按设定图复现角色拆件流程。pnpm 本地运行，可部署至 Cloudflare Workers。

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

- MediaPipe ARKit 52 纯本地面捕，含隐私点云模式
- 零 SDK 自研 WebGL2 2.5D 引擎与 Physics3 物理系统
- GitHub 仓库即扩展源的角色/配饰/插件包体系
- 内置可复用 Agent Skill（nb3-live2d-studio）

## 适用场景

- 在浏览器中给 Live2D 角色做摄像头面捕演示
- 托管透明桌宠浮窗与虚拟形象展示
- 用 AI Agent 从一张设定图复现分层 Live2D 角色
- 通过链接分享社区创作的角色与插件包

## 场景标签

 · 领域:动画/虚拟形象工具

## 证据(README 行号)

> L150: - **零 SDK 自研 WebGL2 2.5D 引擎**（`banana-live2d-player`）：不依赖闭源 Cubism SDK；实现 4×4 三次贝塞尔曲面变形（FFD）、1D 贝塞尔路径变形、`Body → Ne
> L159: 本仓库内置了一套完整封装、经过实战验证的 **Agent Skill**：`.agents/skills/nb3-live2d-studio/SKILL.md`。任何支持 Skill 的 AI Coding Agent（如 An

## 星数曲线

```mermaid
xychart-beta
    title "Misakago/langcore-live2d-studio 星数(近 19 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 318 --> 4496
    line [666, 2092, 2719, 2963, 3133, 3388, 3478, 3608, 3646, 3712, 3770, 3842, 3903, 3978, 4021, 4063, 4112, 4148, 4148]
```

2026-12-10 666 → 2026-12-29 4,148（+3,482）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `f3f0bf84efd2` · [字段定义](../../DATASET.md)*
