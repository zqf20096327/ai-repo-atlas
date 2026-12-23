# AtlasCloudAI/atlas-cloud-skills

⭐ 52 · JavaScript · 推送 2026-12-22 · [GitHub](https://github.com/AtlasCloudAI/atlas-cloud-skills) · [官网](https://www.atlascloud.ai) · 组织维护 · 中文 README

**让 Claude Code 等 coding agent 调用 Atlas Cloud 300+ 模型的技能包**

面向 Claude Code、Codex、Gemini CLI 等 AI 编码代理的技能集合：安装后可在编码会话内生成图像/视频/音频/3D 及调用 LLM 聊天，通过统一的 OpenAI 兼容 API key 访问 Atlas Cloud 的 611 个模型。含 atlas-cloud 主技能（API 参考、MCP 工具文档、Python/Node/cURL 模板）、Seedance 视频子技能（分镜规划、参考管理）与模型无关的视频提示词编译技能。需 Atlas Cloud API key 按量计费；另提供 MCP Server 安装方式。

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

- 3 个技能：主 API 集成、Seedance 2.5 视频子技能、跨模型视频提示词编译
- 文档化全套 Atlas MCP 工具（模型发现、生成、预测查询、资产管理、上传）
- npx 一行安装，支持 MCP Server 接入 Cursor/Zed/JetBrains 等 MCP 兼容客户端
- OpenAI SDK 兼容的 LLM 接口与计费前报价机制

## 适用场景

- 在编码代理里直接生成产品图和短视频素材
- 用 Seedance 技能做多镜头分镜与角色一致性视频
- 在多个视频模型间复用同一份提示词 spec 做对比测试

## 场景标签

`提示工程` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L15: Use Atlas Cloud's 300+ image / video / LLM models inside Claude Code, Codex, Gemini CLI, and other AI coding agents
> L48: - Every Atlas MCP tool documented, with which clients get which: model discovery (`atlas_list_models`, including re
> L47: - Complete API reference for image generation, video generation, LLM chat, media upload, and quick generation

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0bfc779055e2` · [字段定义](../../DATASET.md)*
