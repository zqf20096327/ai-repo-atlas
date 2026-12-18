# AtlasCloudAI/atlas-cloud-skills

⭐ 50 · JavaScript · 推送 2026-12-17 · [GitHub](https://github.com/AtlasCloudAI/atlas-cloud-skills) · [官网](https://www.atlascloud.ai) · 组织维护 · 中文 README

**让编程 Agent 调用 300+ 模型生成图像/视频的技能包**

面向 Claude Code、Codex、Gemini CLI 等编程 Agent 的技能集合：通过 Agent Skills 或 MCP 服务器接入 Atlas Cloud API，从编码环境内生成图像、视频、3D、音频并调用 LLM。包含 API 参考文档、Python/Node/cURL 代码模板、计费前报价机制，以及面向 Seedance 视频模型的镜头规划子技能和跨模型的提示词规范编译技能。安装需 npx/shell 脚本/手动复制三种方式，运行需 Atlas Cloud API key。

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

- 300+ 模型经单一 OpenAI 兼容 API key 调用（604 个在线模型）
- atlas-cloud 技能提供完整 API 参考与 Python/Node.js/cURL 模板
- 计费前报价（atlas_cancel_quote）与资产库、预测历史等 MCP 工具
- universal-video-prompt-skill 将提示词规范编译为多模型方言

## 适用场景

- 在编码 Agent 中直接生成产品图与短视频素材
- 为 Seedance/Kling 等视频模型做镜头规划与跨模型提示词复用
- 通过 MCP 在 Cursor、JetBrains 等 IDE 客户端中调用生成能力

## 场景标签

`提示工程` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L15: Use Atlas Cloud's 300+ image / video / LLM models inside Claude Code, Codex, Gemini CLI, and other AI coding agents
> L47: - Complete API reference for image generation, video generation, LLM chat, media upload, and quick generation
> L82: npx skills add AtlasCloudAI/atlas-cloud-skills

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/atlas-cloud-skills 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18"]
    y-axis "stars" 44 --> 51
    line [45, 46, 47, 48, 49, 50, 50]
```

2026-11-19 45 → 2026-12-18 50（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `808733d1ce66` · [字段定义](../../DATASET.md)*
