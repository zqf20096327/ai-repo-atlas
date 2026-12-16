# Misakago/langcore-live2d-studio

⭐ 3,388 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/Misakago/langcore-live2d-studio) · [官网](https://langcore-live2d-studio.togetherconsider.workers.dev) · 组织维护 · 中文 README

**浏览器里的 Live2D 工作室：设定图拆层、面捕驱动虚拟形象**

零 SDK 的 WebGL2 Live2D 工作室：从一张设定图拆出 47 个图层，自研引擎实现贝塞尔曲面变形、Physics3 多段摆锤物理与二次元渲染约定；MediaPipe 本地追踪 ARKit 52 面部信号，隐私模式默认隐藏摄像头画面。桌面端与移动端 UI 支持 5 种语言切换，附带桌宠透明浮窗、全息卡/SAR 闪卡导出、去中心化 GitHub 扩展包体系，以及供 AI Coding Agent 读取的 nb3-live2d-studio Skill。源代码采用 AGPL-3.0，角色素材为 CC BY-NC-ND 4.0。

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

- 零 SDK 自研 WebGL2 2.5D 引擎，不依赖闭源 Cubism SDK
- Nano Banana 3 从设定图拆出 47 层角色部件
- 纯本地 MediaPipe Face Landmarker 面捕（ARKit 52）+ 隐私点云模式
- 内置 Agent Skill，AI Coding Agent 可按 6 阶段复现角色工作台

## 适用场景

- 把一张角色设定图端到端做成可交互的 Web Live2D 形象
- 浏览器内做面部捕捉驱动的虚拟形象直播/演示
- 通过 GitHub 扩展包链接分享自定义 Live2D 角色与插件

## 场景标签

`人脸识别` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L138: 语核酱的 47 个图层由 Nano Banana 3 从一张设定图拆出。WebGL2 负责网格变形，MediaPipe 在本地追踪 52 项面部信号。
> L155: - **零 SDK 自研 WebGL2 2.5D 引擎**（`src/engine/`）：不依赖闭源 Cubism SDK；实现 4×4 三次贝塞尔曲面变形（FFD）、1D 贝塞尔路径变形、`Body → Neck → Head
> L164: 本仓库内置了一套完整封装、经过实战验证的 **Agent Skill**：`.agents/skills/nb3-live2d-studio/SKILL.md`。任何支持 Skill 的 AI Coding Agent（如 An

## 星数曲线

```mermaid
xychart-beta
    title "Misakago/langcore-live2d-studio 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 394 --> 3660
    line [666, 2092, 2719, 2963, 3133, 3388]
```

2026-12-10 666 → 2026-12-16 3,388（+2,722）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e9f202db35f0` · [字段定义](../../DATASET.md)*
