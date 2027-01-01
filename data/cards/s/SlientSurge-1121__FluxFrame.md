# SlientSurge-1121/FluxFrame

⭐ 3 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/SlientSurge-1121/FluxFrame) · 个人维护 · 中文 README

**面向视频创作者的本地无限画布 AI 视频生成与编排工作台**

本地运行的无限画布视频生成工作台，基于 React Flow 白板节点交互，对接 MiniMax-H3 的 ComfyUI 工作流：支持首尾帧与多参考图生视频、@召唤素材映射官方标签、批抽卡与 Seed 锁定、双栏 AI 提示词优化器（兼容 OpenAI/Gemini 接口）。提供自动探测 ComfyUI、SSH 隧道与公网直连两种连接方式，附 Google Colab 与优云智算部署脚本；成片经本地 FFmpeg 做截帧、拼接、补帧等后处理，零遥测保存于本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- React Flow 无限画布：节点连线、工程保存与恢复
- @召唤素材自动映射 MiniMax-H3 官方 <Image>/<Video>/<Audio> 标签
- FL2VA 与 REF2VA 两种生视频工作流，自动探测 INT8 模型与 Turbo LoRA 加速开关
- 本地 FFmpeg 后处理：截帧接龙、拼接配乐、60fps 补帧/变速/超分

## 适用场景

- 在画布上编排角色/场景/道具素材批量生成视频片段
- 用 AI 拆镜与提示词优化器辅助分镜创作
- 本地剪辑拼接云端生成的多段视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: > 一款本地运行的 **即梦风格自由白板 AI 视频导演工作台**，专为 **MiniMax-H3 (ComfyUI)** 打造，支持自动识别本地 ComfyUI，并附带已实测验证的 **Google Colab / 优云智算 (C
> L8: - **完整对接 MiniMax-H3 官方 ComfyUI API**：
> L16:  - 内置 **双栏 AI 提示词优化器**（兼容 OpenAI 格式接口与原生 Gemini API，内置 5 套影视/漫改/换人配方）。

## 星数曲线

```mermaid
xychart-beta
    title "SlientSurge-1121/FluxFrame 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fd5fe512168f` · [字段定义](../../DATASET.md)*
