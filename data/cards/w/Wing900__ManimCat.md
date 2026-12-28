# Wing900/ManimCat

⭐ 528 · TypeScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Wing900/ManimCat) · [官网](https://manimcat.5051001.xyz/) · 个人维护 · 中文 README

**AI 数学动画生成器：自然语言生成 Manim 视频/图像**

从 manim-video-generator 完全重写的数学教学视觉创作系统，以 Workflow 模式（直接生成）与 Agent 模式（Studio 协作，开发中）双轨组织，动画走 ManimGX 引擎、静态图走 matplotlib。用户在浏览器输入自然语言描述，经规划卡确认后生成视频或图像，可预览、修改与再渲染；生成失败时后端依据行号向模型请求补丁，默认每任务自动修复六轮。后端 Express+Bull+Redis，支持 OpenAI 兼容上游（CatKey 或 BYOK）。浏览器渲染需 WebGPU 与 WebCodecs H.264，MP4 存于 IndexedDB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言生成/修改/重渲染动画与静态教学图
- Workflow 与 Agent 双模式，Agent 模式含逐场景对话与工具调用展示
- 自动代码修复：诊断信息发送后端请求补丁，默认六轮
- 浏览器端渲染（WebGPU+WebCodecs）与服务器沙箱渲染可选

## 适用场景

- 为课堂讲解生成数学概念动画
- 生成例题拆解的步骤可视化视频
- 迭代编辑静态数学图表与教学插图

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L10:  Turn a math question into an animation or illustration
> L27: It is designed for classroom explanation, worked-example breakdowns, and visual reasoning tasks. You can use natura
> L109: - Backend: Express + TypeScript, Bull + Redis, OpenAI-compatible upstream routing, Studio agent runtime, optional 

## 星数曲线

```mermaid
xychart-beta
    title "Wing900/ManimCat 星数(近 13 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 518 --> 529
    line [519, 521, 524, 526, 527, 528, 527, 526, 525, 526, 527, 528, 528]
```

2026-11-29 519 → 2026-12-28 528（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a733bc146835` · [字段定义](../../DATASET.md)*
