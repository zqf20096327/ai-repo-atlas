# ibenian/algebench

⭐ 10 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ibenian/algebench) · [官网](https://algebench.org) · 个人维护

**给自学者和学生的交互式 3D 数学可视化课堂，带实时 AI 讲解**

基于 Three.js/MathBox 的交互式 3D 数学课程应用：场景带可调参数与实时模拟，AI 讲解员以语音解说场景并支持实时打断提问；证明步骤逐条展示推导并同步 3D 视图，语义图将表达式解析为变量与运算关系的交互流程图。讲解由 Google Gemini 驱动，需自备 API key，支持三种 TTS 模式（实时流式/缓冲/仅 TTS）。本地经 git clone 脚本运行或直接用 Hugging Face 预构建 Docker 镜像，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时 AI 讲解员：解说场景并即时回答用户的 what/how/why 提问
- 证明步骤与语义图、3D 视图三者联动同步
- 三种 TTS 模式：Gemini Live 流式（约200ms延迟）、缓冲回退、仅 Gemini TTS
- Apple Silicon 上通过 uv 保证原生 arm64 运行环境

## 适用场景

- 自学线性代数/量子力学等概念时边看模拟边听讲解
- 课堂上向学生演示可交互的 3D 数学场景
- 点击证明步骤查看每步推导依据与变化区域

## 场景标签

`语音合成` `教程课程` · 领域:内容生成

## 证据(README 行号)

> L10: Interactive 3D lessons with a live AI narrator. Spin up a scene, listen to it explain itself, then interrupt and as
> L153: AlgeBench's AI narrator runs on Google's Gemini models, so you need your own

## 星数曲线

```mermaid
xychart-beta
    title "ibenian/algebench 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `41ccd4006c3d` · [字段定义](../../DATASET.md)*
