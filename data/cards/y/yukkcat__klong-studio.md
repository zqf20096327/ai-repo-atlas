# yukkcat/klong-studio

⭐ 30 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/yukkcat/klong-studio) · [官网](https://studio.klong.lat) · 个人维护 · 中文 README

**面向创作者的一体化 AI 生图/生视频/多智能体工作台**

基于 Vue 3.5 与 Python 3.10+ 的开源创作工作台（MIT），提供多智能体对话台、图像生成台、视频生成台与 1,700+ 提示词画廊。本地模式可自动发现并桥接本机的 Codex、Claude Code、Antigravity CLI，同步模型与思考档位；生图支持 GIF 动图、SVG、蒙版重绘等参数，视频以统一异步任务流通调 11 款模型。部署提供交互式一键脚本、Docker Compose 镜像与让 AI 代为部署的指令文案，仓库另含可挂载给智能体的 klong-image Skill。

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

- 本地模式自动发现并桥接 Codex / Claude Code / Antigravity，同步模型与思考档位
- 一套异步任务流通调 11 款视频模型，支持参考图/视频/音频、首尾帧与续拍编辑
- 生图支持 GIF 多帧、SVG 矢量、Mask 蒙版与精确像素参数
- 内置 1,700+ 提示词卡片，可一键带入生图台或 Agent 对话

## 适用场景

- 在一个界面里用多个 CLI 智能体对话并切换模型档位
- 为生图与生视频统一管理提示词、参考素材和模型调用
- 把生图能力作为 Skill 挂载给编程助手，在对话中直接生成图片视频

## 场景标签

`图像生成` `视频生成` `多智能体` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5:  面向创作者与开发者的开源 AI 多智能体 + 全系图像生成 + 全系视频生成 + 提示词库一体化工作台 &amp; Agent Skills。
> L22: |🤖|多智能体工作台|内置联网「小恐龙 Agent」，本地模式自动发现并桥接本机 **Codex**、**Claude Code / Claude Desktop**、**Google Antigravity**，同步模型与思考档
> L24: |🎬|11 款视频模型|一套标准异步任务流通调 **Seedance 2.5 / 2.0 全系**（生成/编辑/续拍延长/首尾帧/图+视频+音频多模态参考）、**Grok Video 1.5**（1-15s + 14 图参考 + 

## 星数曲线

```mermaid
xychart-beta
    title "yukkcat/klong-studio 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 20 --> 31
    line [21, 26, 27, 28, 29, 30, 30]
```

2026-12-09 21 → 2026-12-19 30（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `639fd3c55ec8` · [字段定义](../../DATASET.md)*
