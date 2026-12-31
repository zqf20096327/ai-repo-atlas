# Misakago/langcore-live2d-studio

⭐ 4,290 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 组织维护 · 中文 README

**VTuber 创作者的 WebGL2 Live2D 动画与本地面捕工作台**

开源的 Live2D 网页工作台：自研零 SDK WebGL2 2.5D 引擎渲染分层角色，MediaPipe 在本地追踪 52 项面部信号实现摄像头面捕与口型同步，支持桌宠模式、参数编辑、造型导出与分享链接。角色图层可由 Nano Banana 3 从单张设定图自动拆出（语核酱 47 层），仓库内置可复用的 Agent Skill 供 AI Coding Agent 端到端复现角色工作台，并通过 GitHub 扩展包体系加载第三方角色与插件。pnpm 本地运行，可部署到 Cloudflare Workers。源码 AGPL-3.0，角色素材 CC BY-NC-ND。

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

- 零 SDK 自研 WebGL2 引擎，不依赖闭源 Cubism SDK
- MediaPipe ARKit 52 纯本地隐私面捕，含口型同步
- Nano Banana 3 单张设定图自动拆出分层角色，附可复用 Agent Skill
- GitHub 扩展包体系（?pkg=owner/repo）加载第三方角色、配饰与沙箱插件

## 适用场景

- 为自己的虚拟主播皮套做面捕驱动和动作展示
- 用 AI 把一张立绘设定图拆件并生成可交互的 Live2D 角色
- 部署自己的 Live2D 角色展示站点并分享扩展包链接

## 场景标签

 · 领域:虚拟形象/动画工具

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `cdfd95a6291f` · [字段定义](../../DATASET.md)*
