# AtlasCloudAI/atlas-cloud-skills

⭐ 52 · JavaScript · 推送 2026-12-22 · [GitHub](https://github.com/AtlasCloudAI/atlas-cloud-skills) · [官网](https://www.atlascloud.ai) · 组织维护

**给 AI 编码代理接入 Atlas Cloud 300+ 模型的技能包**

为 Claude Code、Codex、Gemini CLI 等 AI 编码代理提供的技能包，通过 Atlas Cloud API 调用 611 个模型：视频（289）、图像（147）、3D（14）、LLM（88）、音频（18）。包含三个技能：atlas-cloud 提供 API 参考与 MCP 工具文档；seedance-2-5-skill 做镜头规划与参考资产分配；universal-video-prompt-skill 生成跨模型可移植的提示词规格。通过 npx 或 shell 脚本安装，需 Atlas Cloud API key；另提供 MCP Server 供各类客户端使用。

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

- 三个技能分层：通用 API 技能 + Seedance 镜头规划技能 + 跨模型提示词规格技能
- 覆盖视频、图像、3D、TTS/音乐/ASR、LLM 聊天共 611 个模型的端点
- MCP Server 支持 Cursor、Windsurf、VS Code、JetBrains 等 MCP 兼容客户端
- 技能文档提供 Python、Node.js/TypeScript、cURL 代码模板与 OpenAI SDK 兼容指南

## 适用场景

- 在 Claude Code 里生成产品图和短视频广告素材
- 同一份视频脚本编译到多个视频模型的提示词规格
- 在编码代理内调用 TTS、ASR、LLM 等多类模型接口

## 场景标签

`提示工程` `编码 Agent` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L15: Use Atlas Cloud's 300+ image / video / LLM models inside Claude Code, Codex, Gemini CLI, and other AI coding agents
> L47: - Complete API reference for image generation, video generation, LLM chat, media upload, and quick generation
> L82: npx skills add AtlasCloudAI/atlas-cloud-skills

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/atlas-cloud-skills 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 45 --> 53
    line [46, 47, 48, 49, 50, 51, 52, 52]
```

2026-11-24 46 → 2026-12-23 52（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7c6fc4ed0a3a` · [字段定义](../../DATASET.md)*
