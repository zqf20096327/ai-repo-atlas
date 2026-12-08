# AtlasCloudAI/atlas-cloud-skills

⭐ 48 · JavaScript · 推送 2026-12-06 · [GitHub](https://github.com/AtlasCloudAI/atlas-cloud-skills) · [官网](https://www.atlascloud.ai) · 组织维护 · 中文 README

**为编码 Agent 提供的 Atlas Cloud 技能：调用 300+ 模型生成图像/视频**

Atlas Cloud 官方提供的 Agent 技能集，安装后可在 Claude Code、Codex、Gemini CLI 等编码 Agent 中调用 Atlas Cloud 的 608 个模型：图像生成（157）、视频生成（264）、3D（20）、LLM 对话（91）、音频 TTS/音乐/ASR（22）。核心 skill 提供完整 API 参考、MCP 工具文档、Python/Node/cURL 代码模板与定价信息；另含 Seedance 视频专用 skill 与模型无关的跨模型 prompt spec skill。使用需在 Atlas Cloud 控制台获取 API key 并设置环境变量，按调用量计费。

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

- 一个 API key 接入 300+ 图像/视频/LLM/音频模型，OpenAI 兼容
- atlas-cloud skill 内置 API 参考、MCP 工具文档与多语言代码模板
- seedance-2-5-skill 提供镜头规划、参考素材分配等可控视频生成流程
- universal-video-prompt-skill 将 prompt spec 与模型方言分离，支持跨模型迁移

## 适用场景

- 在编码 Agent 里直接生成产品广告短片与角色设定图
- 为多个视频模型编写只差方言的对比测试 prompt
- 通过 MCP Server 在 Cursor、VS Code 等编辑器中调用 Atlas Cloud 模型

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L15: Use Atlas Cloud's 300+ image / video / LLM models inside Claude Code, Codex, Gemini CLI, and other AI coding agents
> L45: Quickly integrate Atlas Cloud API into your projects. This skill provides:
> L48: - Every Atlas MCP tool documented, with which clients get which: model discovery (`atlas_list_models`, including re

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/atlas-cloud-skills 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-20", "2026-11-28", "2026-12-07", "2026-12-08"]
    y-axis "stars" 44 --> 49
    line [45, 46, 47, 48, 48]
```

2026-11-08 45 → 2026-12-08 48（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e008e284ca22` · [字段定义](../../DATASET.md)*
