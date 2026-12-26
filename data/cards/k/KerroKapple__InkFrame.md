# KerroKapple/InkFrame

⭐ 31 · Dart · MIT · 推送 2026-12-25 · [GitHub](https://github.com/KerroKapple/InkFrame) · 个人维护 · 中文 README

**本地优先的 AI 影视创作工作站，节点画布串联图像视频生成**

基于 Flutter Desktop 的桌面应用（macOS + Windows），以节点画布把 prompt → 图像 → 视频的生成流程串联起来，内置 9 个服务商适配（DashScope Wanx、Kling、Gemini、GPT-Image 等），项目数据与 API key 均存于本地（嵌入式 PostgreSQL 与系统钥匙串）。提供 AI 导演（Claude）把剧本拆分为分镜链、角色参考图库、序列播放与 ffmpeg 导出 mp4。当前为 Alpha（v0.1.0-alpha.11），需自备 Flutter/Dart 环境从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 节点画布串联 prompt→图像→视频生成，9 个内置 provider 可混搭
- AI 导演（Claude）将剧本拆分为带镜头参数的分镜，人工确认后生效
- 本地优先：项目存嵌入式 PostgreSQL，key 存系统 Keychain/Credential Manager
- 内置 fake provider 的离线开发模式，不消耗 API 配额

## 适用场景

- 在本地把剧本拆成分镜并逐镜头生成图像/视频
- 一个项目内混用不同厂商的图像与视频模型
- 保持角色一致性的短片/分镜预演制作

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L15: InkFrame is a desktop workstation for AI-driven filmmaking. A node-based canvas lets you chain
> L16: prompt → image → video through real providers — DashScope (Wanx), Kling, Gemini, and more (9
> L29: - **Script to sequence** — paste a script and split it into a shot chain (rule-based or with the AI director); shot

## 星数曲线

```mermaid
xychart-beta
    title "KerroKapple/InkFrame 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-27 30 → 2026-12-26 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d330eaefb202` · [字段定义](../../DATASET.md)*
