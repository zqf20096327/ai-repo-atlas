# AtlasCloudAI/atlas-cloud-skills

⭐ 52 · JavaScript · 推送 2026-12-31 · [GitHub](https://github.com/AtlasCloudAI/atlas-cloud-skills) · [官网](https://www.atlascloud.ai) · 组织维护

**为 Claude Code 等 coding agent 接入 Atlas Cloud 300+ 图像/视频/LLM 模型的技能包**

一套面向 AI coding agent 的技能（Skills）集合，通过 npx 安装后，agent 内可读取 Atlas Cloud API 参考文档并调用图像生成、视频生成、TTS/ASR、3D 生成与 LLM chat 等端点。包含通用 atlas-cloud 技能（MCP 工具文档、Python/Node/cURL 模板、定价信息）、Seedance 视频专用子技能（分镜路由、参考素材分配）与模型无关的通用视频提示词规范技能。使用需注册 Atlas Cloud API key 并设置环境变量；计费按生成次数收取，每次收费前提供报价。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Claude Code、Codex、Gemini CLI 等 agent 中调用 622 个模型（视频 295、图像 163、LLM 65、3D 14、音频 22）
- atlas-cloud 技能含完整 API 参考、Python/Node.js/TypeScript/cURL 模板与 OpenAI SDK 兼容指南
- 提供 npx 一行安装、shell 脚本与手动复制三种安装方式
- 附 25 个工作流配方（商品渲染转广告、多镜头短剧、横转竖等）

## 适用场景

- 在编码 agent 里直接生成产品图和宣传视频
- 用统一 API key 在多个视频模型间跑同一提示词做对比
- 给 agent 添加 TTS、语音转写、3D 资产生成能力

## 场景标签

`图像生成` `视频生成` `语音合成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: Use Atlas Cloud's 300+ image / video / LLM models inside Claude Code, Codex, Gemini CLI, and other AI coding agents
> L47: - Complete API reference for image generation, video generation, LLM chat, media upload, and quick generation
> L48: - Every Atlas MCP tool documented, with which clients get which: model discovery (`atlas_list_models`, including re

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/atlas-cloud-skills 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-21", "2027-01-01"]
    y-axis "stars" 46 --> 53
    line [47, 48, 49, 50, 51, 52, 52]
```

2026-12-03 47 → 2027-01-01 52（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f7ac1c466ad8` · [字段定义](../../DATASET.md)*
