# charliewwdev/OpenMontage

⭐ 138 · Python · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/charliewwdev/OpenMontage) · [官网](https://openmontage.dtok.io) · 个人维护 · 中文 README

**自托管的 AI 短剧/短视频/广告生成工坊**

一个可自托管的 Web 工作室，用户输入一句话创意后按七阶段生产线产出短剧或短视频：剧本、角色、场景、道具、分镜与镜头、配音、剪辑，每阶段可单独重跑或替换版本，也可由创作 Agent 后台跑完整管线。自带爆款内容广场、技能市场与无限画布节点图。文本/图像/视频模型密钥由用户自备（LLM、火山引擎 Seedream/Seedance 或自有 ComfyUI），配音默认 edge-tts，剪辑用 FFmpeg，通过 Docker Compose 一键部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句话创意到成片的七阶段可编辑生产线（剧本→角色→分镜→镜头→配音→剪辑）
- 创作 Agent 可后台自动运行完整管线并支持逐阶段重跑
- 无限画布以节点图展示七阶段进度，技能市场可安装社区技能
- 自带爆款内容广场，含抖音/TikTok/小红书等平台的分节拍模板

## 适用场景

- 用 AI 批量制作 9:16 竖屏短剧
- 为电商产品生成带货短视频
- 参照平台爆款 playbook 快速搭建内容项目

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L48: OpenMontage Drama Studio is a web studio for making short-form video with AI. You describe an idea in one
> L53: - **Bring your own keys.** Text models, image models and video models are configured per account in *Model settings
> L159: |Text LLM key|❌ **you provide** for script/generation: DeepSeek, OpenAI, Claude, Gemini, Qwen, …|

## 星数曲线

```mermaid
xychart-beta
    title "charliewwdev/OpenMontage 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 63 --> 144
    line [69, 71, 72, 75, 81, 85, 91, 93, 95, 102, 108, 111, 113, 115, 118, 122, 123, 125, 126, 131, 133, 135, 138, 138]
```

2026-11-26 69 → 2026-12-25 138（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `83878c3809ff` · [字段定义](../../DATASET.md)*
