# AtlasCloudAI/atlas-cloud-skills

⭐ 47 · JavaScript · 推送 2026-12-05 · [GitHub](https://github.com/AtlasCloudAI/atlas-cloud-skills) · [官网](https://www.atlascloud.ai) · 组织维护 · 中文 README

**给 AI 编码代理接入图像/视频/LLM 生成的技能包**

为 Claude Code、Codex、Gemini CLI 等 AI 编码代理提供技能包，通过 Atlas Cloud API 调用其平台上的图像、视频、3D、音频与 LLM 模型。包含主技能（API 参考与 atlas_* MCP 工具文档、Python/Node/cURL 模板）、Seedance 视频专用子技能与跨模型通用视频提示技能。支持 npx/npm、shell 脚本或手动复制安装，需配置 ATLASCLOUD_API_KEY 环境变量，另提供 MCP Server 接入方式。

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

- atlas_list_models/atlas_generate_image/atlas_generate_video 等 MCP 工具，计费前先行报价
- 3 个技能：主 API 技能、Seedance 2.5 分镜子技能、模型无关的视频提示编译技能
- 中英双语参考文档，中文请求走专用工作流
- 提供 MCP Server 与 CLI、ComfyUI、n8n 等多种接入形态

## 适用场景

- 在编码代理里直接生成产品图或广告视频
- 多视频模型间复用同一份提示规格做对比
- 在 IDE/编辑器中通过 MCP 调用 Atlas Cloud 模型

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L15: Use Atlas Cloud's 300+ image / video / LLM models inside Claude Code, Codex, Gemini CLI, and other AI coding agents
> L48: - Every Atlas MCP tool documented, with which clients get which: model discovery (`atlas_list_models`, including re

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/atlas-cloud-skills 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-20", "2026-11-28", "2026-12-06"]
    y-axis "stars" 42 --> 48
    line [43, 45, 46, 47, 47]
```

2026-11-06 43 → 2026-12-06 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a6c47688dec6` · [字段定义](../../DATASET.md)*
