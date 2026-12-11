# AtlasCloudAI/atlas-cloud-skills

⭐ 50 · JavaScript · 推送 2026-12-10 · [GitHub](https://github.com/AtlasCloudAI/atlas-cloud-skills) · [官网](https://www.atlascloud.ai) · 组织维护

**为编程 Agent 接入 300+ 图像/视频/LLM 模型的技能包**

Atlas Cloud 提供的 Skills 集合，可在 Claude Code、Codex、Gemini CLI 等编程 Agent 中调用其托管的图像生成、视频生成、TTS/ASR、3D 与 LLM 对话模型。包含 API 参考文档技能、Seedance 视频分镜技能与跨模型提示词规格技能，通过 MCP 服务器或 REST/CLI 提交生成任务，采用 OpenAI 兼容接口，按 API key 计费，安装前需在控制台获取密钥。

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

- 单一 API key 调用 612 个在线模型（视频 268、图像 157、LLM 90、音频 22、3D 20）
- 提供 17 个文档化的 Atlas MCP 工具，含模型发现、生成、历史与资产管理
- Seedance 技能支持分镜规划、参考素材分配与首末帧续接
- 跨模型提示词规格技能可将同一 brief 编译为不同视频模型的方言

## 适用场景

- 在编程 Agent 中直接生成产品宣传短视频
- 用同一提示词规格在多个视频模型间做对比测试
- 为 Agent 添加 TTS、ASR 与图像/3D 生成能力

## 场景标签

`图像生成` `视频生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L15: Use Atlas Cloud's 300+ image / video / LLM models inside Claude Code, Codex, Gemini CLI, and other AI coding agents
> L48: - Every Atlas MCP tool documented, with which clients get which: model discovery (`atlas_list_models`, including re

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/atlas-cloud-skills 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-20", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 44 --> 51
    line [45, 46, 47, 48, 49, 50, 50]
```

2026-11-12 45 → 2026-12-11 50（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `37e35157c924` · [字段定义](../../DATASET.md)*
