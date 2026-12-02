# AtlasCloudAI/atlas-cloud-skills

⭐ 47 · JavaScript · 推送 2026-12-01 · [GitHub](https://github.com/AtlasCloudAI/atlas-cloud-skills) · [官网](https://www.atlascloud.ai) · 组织维护 · 中文 README

**为编码 Agent 提供图像/视频生成与 300+ 模型调用的技能包**

面向 Claude Code、Codex、Gemini CLI 等 AI 编码代理的技能集：安装后可通过统一 API key 调用 Atlas Cloud 平台 609 个在线模型（视频 260、图像 167、3D 20、LLM 96、音频 21），执行文生图、文生视频、TTS、ASR、3D 生成与 LLM 对话。包含 atlas-cloud 主技能（MCP 工具文档、Python/Node/cURL 模板）、Seedance 视频分镜子技能与跨模型提示词规范技能，另提供 MCP Server 与环境变量配置，调用前显示计费报价。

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

- 一个 API key（OpenAI 兼容）调用 609 个图像/视频/3D/LLM/音频模型
- atlas-cloud 技能内置 MCP 工具文档与 Python/Node.js/cURL 代码模板
- seedance-2-5 子技能提供分镜路线选择与多引用管理，中英双语参考
- universal-video-prompt-skill 生成可跨视频模型移植的提示词规范

## 适用场景

- 在编码 Agent 里直接生成产品图与短视频素材
- 为同一脚本批生成多模型对比的视频提示词
- 通过 Agent 调用 TTS/ASR/3D 生成能力

## 场景标签

`图像生成` `视频生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L15: Use Atlas Cloud's 300+ image / video / LLM models inside Claude Code, Codex, Gemini CLI, and other AI coding agents
> L48: - Every Atlas MCP tool documented, with which clients get which: model discovery (`atlas_list_models`, including re
> L77: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/atlas-cloud-skills 星数(近 8 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-28", "2026-12-02"]
    y-axis "stars" 42 --> 48
    line [43, 44, 45, 43, 45, 46, 47, 47]
```

2026-10-30 43 → 2026-12-02 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `e1c40b4f0d27` · [字段定义](../../DATASET.md)*
