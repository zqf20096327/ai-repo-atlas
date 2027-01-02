# AtlasCloudAI/atlas-cloud-skills

⭐ 52 · JavaScript · 推送 2027-01-01 · [GitHub](https://github.com/AtlasCloudAI/atlas-cloud-skills) · [官网](https://www.atlascloud.ai) · 组织维护

**为编码 Agent 接入 Atlas Cloud 的 300+ 图像/视频/LLM 模型技能集**

面向 Claude Code、Codex、Gemini CLI 等 AI 编码工具的技能包：安装后通过 Atlas Cloud API 在编码 Agent 内调用 627 个模型（视频 299、图像 163、3D 14、LLM 66、音频 22），覆盖图像生成、视频生成、TTS/音乐/ASR、3D 生成与 LLM 聊天。含 OpenAI 兼容接口、MCP Server 接入、Python/Node.js/cURL 代码模板、25 个工作流示例，以及 Seedance 视频专用与跨模型通用 prompt 技能。使用需自备 Atlas Cloud API key，按用量计费。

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

- 一个 API key 调用 627 个模型，OpenAI 兼容接口
- 提供 MCP Server 与技能两种接入方式，支持 20+ 客户端
- atlas-cloud 技能含 MCP 工具文档、代码模板与错误处理最佳实践
- 中英双语的 Seedance 分镜工作流与模型无关的通用 prompt 规格

## 适用场景

- 在编码 Agent 里直接生成产品图和广告视频
- 把长视频重排为竖屏短视频用于社交平台
- 统一 prompt 规格在多个视频模型间做对比测试
- 通过 API 搭建 TTS 与语音转写的自动化流程

## 场景标签

`图像生成` `视频生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L15: Use Atlas Cloud's 300+ image / video / LLM models inside Claude Code, Codex, Gemini CLI, and other AI coding agents
> L48: - Every Atlas MCP tool documented, with which clients get which: model discovery (`atlas_list_models`, including re
> L120: |**Image Generation**|`POST /api/v1/model/generateImage`|Nano Banana 2, Seedream v5.0, Z-Image|

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/atlas-cloud-skills 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-21", "2027-01-02"]
    y-axis "stars" 46 --> 53
    line [47, 48, 49, 50, 51, 52, 52]
```

2026-12-04 47 → 2027-01-02 52（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c2f64088a423` · [字段定义](../../DATASET.md)*
