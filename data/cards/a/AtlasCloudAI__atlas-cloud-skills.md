# AtlasCloudAI/atlas-cloud-skills

⭐ 52 · JavaScript · 推送 2026-12-30 · [GitHub](https://github.com/AtlasCloudAI/atlas-cloud-skills) · [官网](https://www.atlascloud.ai) · 组织维护

**让 Claude Code 等 AI 编码代理调用 300+ 模型生成图像/视频的技能包**

面向 AI 编码代理（Claude Code、Codex、Gemini CLI 等）的技能集合：通过 Atlas Cloud 的 OpenAI 兼容 API，一个 API key 接入 610 个模型，覆盖视频（290）、图像（155）、3D（14）、LLM（70）、音频 TTS/音乐/ASR（21）。包含三个技能：atlas-cloud 提供 API 参考与 MCP 工具文档、Python/Node/cURL 代码模板与错误处理策略；seedance-2-5-skill 提供分镜规划等视频工作流；universal-video-prompt-skill 提供跨模型通用提示词规格编译。安装后需配置 ATLASCLOUD_API_KEY 环境变量；生成按量计费，调用前返回报价。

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

- 单一 API key 以 OpenAI 兼容方式接入 300+ 图像/视频/LLM 模型
- 三个技能分层：通用 API 接入、Seedance 视频工作流、跨模型提示词规格编译
- 配套 Atlas Cloud MCP Server，支持 Cursor/Windsurf/Zed/JetBrains 等 MCP 客户端
- 提供 25 个现成工作流 recipe（产品广告、多镜头短剧、竖版短视频等）

## 适用场景

- 在编码代理中直接生成产品渲染图与宣传视频
- 用同一提示词规格在多个视频模型间做对比测试
- 为 TikTok/Reels 将长视频重制为竖版短片

## 场景标签

`图像生成` `视频生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L15: Use Atlas Cloud's 300+ image / video / LLM models inside Claude Code, Codex, Gemini CLI, and other AI coding agents
> L47: - Complete API reference for image generation, video generation, LLM chat, media upload, and quick generation
> L130: ## MCP Server

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/atlas-cloud-skills 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-31"]
    y-axis "stars" 46 --> 53
    line [47, 48, 49, 50, 51, 52, 52]
```

2026-12-02 47 → 2026-12-31 52（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `706e9d19be38` · [字段定义](../../DATASET.md)*
