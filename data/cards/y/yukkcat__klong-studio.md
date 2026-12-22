# yukkcat/klong-studio

⭐ 30 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yukkcat/klong-studio) · [官网](https://studio.klong.lat) · 个人维护 · 中文 README

**面向创作者与开发者的多智能体+AI 生图/视频+提示词一体化工作台**

基于 Vue 3.5 与 Python 3.10+ 的开源创作工作台：多智能体对话台可本地桥接本机 Codex、Claude Code/Claude Desktop、Google Antigravity 并同步模型与思考档位；图像台支持 GPT Image 系、Seedream、Grok Imagine、Nano Banana/Gemini 等生图与精修；视频台以统一异步任务流通调 11 款视频模型；另内置 1,700+ 提示词画廊与可挂载的 Agent Skill（klong-image）。部署提供 Docker 镜像、本机 Python 模式与交互式安装脚本，本机模式解锁本地 CLI 桥接与共享图库。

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

- 本地自动发现并桥接 Codex / Claude Code / Antigravity，同步模型与思考档位
- 统一异步任务流通调 11 款视频模型（Seedance、Grok Video、Wan、MAGI-2 等）
- GPT Image 系生图支持 GIF 多帧、SVG、蒙版局部重绘与 -exact 精确像素
- 内置 skills/klong-image 可挂载给 Codex / Claude Code / Antigravity 直接生图

## 适用场景

- 在一个工作台里切换多个 AI 编程/创作智能体进行对话创作
- 用一套界面调用多种图像与视频生成模型做内容生产
- 把生图/视频能力作为 Skill 挂给 Claude Code 等 AI 助手
- 自托管部署私有 AI 创作台并配置反代使用

## 场景标签

`多智能体` `图像生成` `视频生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5:  面向创作者与开发者的开源 AI 多智能体 + 全系图像生成 + 全系视频生成 + 提示词库一体化工作台 &amp; Agent Skills。
> L22: |🤖|多智能体工作台|内置联网「小恐龙 Agent」，本地模式自动发现并桥接本机 **Codex**、**Claude Code / Claude Desktop**、**Google Antigravity**，同步模型与思考档
> L24: |🎬|11 款视频模型|一套标准异步任务流通调 **Seedance 2.5 / 2.0 全系**（生成/编辑/续拍延长/首尾帧/图+视频+音频多模态参考）、**Grok Video 1.5**（1-15s + 14 图参考 + 

## 星数曲线

```mermaid
xychart-beta
    title "yukkcat/klong-studio 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22"]
    y-axis "stars" 20 --> 31
    line [21, 26, 27, 28, 29, 30, 30]
```

2026-12-09 21 → 2026-12-22 30（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3de46c422672` · [字段定义](../../DATASET.md)*
