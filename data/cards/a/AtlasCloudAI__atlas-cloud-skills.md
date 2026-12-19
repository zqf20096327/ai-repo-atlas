# AtlasCloudAI/atlas-cloud-skills

⭐ 51 · JavaScript · 推送 2026-12-19 · [GitHub](https://github.com/AtlasCloudAI/atlas-cloud-skills) · [官网](https://www.atlascloud.ai) · 组织维护

**给编码 Agent 接入 Atlas Cloud 生图/视频/LLM 的技能包**

为 Claude Code、Codex、Gemini CLI 等 AI 编码 Agent 提供的技能集合，通过 Atlas Cloud API 调用 603 个模型：图像（147）、视频（281）、3D（14）、LLM（89）、音频（18）。atlas-cloud 主技能提供 API 参考、MCP 工具文档、Python/Node.js/cURL 模板与定价信息；另含 Seedance 视频分镜子技能和跨模型的通用视频 prompt 规格技能。安装走 npx 或 shell 脚本，需自备 Atlas Cloud API key，按用量计费。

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

- 通过技能向编码 Agent 暴露 603 个模型的生成与聊天调用（MCP 工具、REST 端点）
- 每次计费前给出报价的生成工具（atlas_generate_image/video/audio 等）
- Seedance 子技能提供分镜规划、参考素材分配与多语种工作流
- 提供 MCP Server 与 OpenAI 兼容的 LLM 端点

## 适用场景

- 在 Claude Code 里直接生成产品图和短视频素材
- 用同一 API key 在多个视频模型间跑 prompt 对比矩阵
- 在编码 Agent 中调用 TTS/ASR 与 3D 生成

## 场景标签

`图像生成` `视频生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L15: Use Atlas Cloud's 300+ image / video / LLM models inside Claude Code, Codex, Gemini CLI, and other AI coding agents
> L43: ### atlas-cloud
> L48: - Every Atlas MCP tool documented, with which clients get which: model discovery (`atlas_list_models`, including re

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/atlas-cloud-skills 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-19"]
    y-axis "stars" 45 --> 51
    line [46, 47, 48, 49, 50, 50]
```

2026-11-20 46 → 2026-12-19 50（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `43c5d6bfcf6d` · [字段定义](../../DATASET.md)*
