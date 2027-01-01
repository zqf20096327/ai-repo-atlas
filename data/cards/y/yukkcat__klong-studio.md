# yukkcat/klong-studio

⭐ 33 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yukkcat/klong-studio) · [官网](https://studio.klong.lat) · 个人维护 · 中文 README

**面向创作者与开发者的多智能体对话与图像视频生成一体化工作台**

基于 Vue 3.5 与 Python 3.10+ 的开源创作工作台，内置联网「小恐龙 Agent」，本机模式自动发现并桥接 Codex、Claude Code、Google Antigravity 等本地 CLI 并同步模型与思考档位；图像生成台支持 GPT Image、Seedream、Grok Imagine、Nano Banana/Gemini 等模型及 GIF/SVG/蒙版精修；视频台以统一异步任务流通调 19 款模型；另含 1,700+ 提示词画廊，仓库内置 klong-image Skill 可挂载给 AI 助手直调生图生视频。MIT 协议，提供 Docker 镜像与交互式安装脚本。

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

- 本地模式自动发现并桥接本机 Codex / Claude Code / Antigravity，同步模型与思考档位
- 19 款视频模型经一套标准异步任务流通调（Seedance、Kling、PixVerse、Gemini 等）
- 内置 1,700+ 多来源提示词卡片，支持检索、筛选与一键带入创作
- 仓库内置 skills/klong-image，可挂载为 Agent Skill 供 AI 助手直接生图生视频

## 适用场景

- 在一个界面里切换多个本地 AI 编程助手进行对话创作
- 用统一接口调用多家图像与视频生成模型出图出片
- 从提示词画廊检索模板并一键带入生图台或 Agent 对话
- 把生图/生视频能力以 Skill 形式挂给 Codex 或 Claude Code

## 场景标签

`多智能体` `提示工程` `AI 助手` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5:  面向创作者与开发者的开源 AI 多智能体 + 全系图像生成 + 全系视频生成 + 提示词库一体化工作台 &amp; Agent Skills。
> L22: |🤖|多智能体工作台|内置联网「小恐龙 Agent」，本地模式自动发现并桥接本机 **Codex**、**Claude Code / Claude Desktop**、**Google Antigravity**，同步模型与思考档
> L24: |🎬|19 款视频模型|一套标准异步任务流通调 **Seedance 2.6 / 2.6 Flash / 2.5 / 2.0 全系**（全档位编辑/续拍延长/首尾帧/图+视+音参考）、**Kling 4.5**（45s 直出 &a

## 星数曲线

```mermaid
xychart-beta
    title "yukkcat/klong-studio 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 20 --> 34
    line [21, 26, 27, 28, 29, 30, 32, 33]
```

2026-12-09 21 → 2027-01-01 33（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c30b33fe4636` · [字段定义](../../DATASET.md)*
