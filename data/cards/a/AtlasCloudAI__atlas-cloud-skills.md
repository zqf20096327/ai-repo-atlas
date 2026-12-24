# AtlasCloudAI/atlas-cloud-skills

⭐ 52 · JavaScript · 推送 2026-12-23 · [GitHub](https://github.com/AtlasCloudAI/atlas-cloud-skills) · [官网](https://www.atlascloud.ai) · 组织维护

**为编码 Agent 接入 Atlas Cloud 300+ 图像/视频/LLM 模型的技能包**

一组安装到 Claude Code、Codex、Gemini CLI 等编码 Agent 的技能（Skills），让 Agent 通过 Atlas Cloud API 调用 594 个在线模型：图像生成（147）、视频生成（290）、3D（14）、LLM 对话（69）、音频 TTS/ASR（18）。atlas-cloud 主技能提供 API 参考、MCP 工具文档、Python/Node/cURL 代码模板与定价信息；另有 Seedance 视频分镜技能与模型无关的视频提示词编译技能。使用需注册获取 Atlas Cloud API key 并设置环境变量，按调用量计费。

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

- atlas-cloud 技能封装模型发现、生成、上传、余额查询等 MCP 工具文档
- 支持经 OpenAI 兼容端点（/v1/chat/completions）调用 LLM 模型
- 提供 Seedance 分镜技能与跨模型通用的视频提示词 spec 编译技能
- 另提供 Atlas Cloud MCP Server，支持 Cursor、VS Code、JetBrains 等 MCP 客户端

## 适用场景

- 在 Claude Code 等编码 Agent 里直接生成图像与视频素材
- 把产品图一键转成短视频广告（官方 recipe 工作流）
- 通过统一 API key 访问多家模型的生成与对话能力

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L15: Use Atlas Cloud's 300+ image / video / LLM models inside Claude Code, Codex, Gemini CLI, and other AI coding agents
> L47: - Complete API reference for image generation, video generation, LLM chat, media upload, and quick generation
> L48: - Every Atlas MCP tool documented, with which clients get which: model discovery (`atlas_list_models`, including re

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/atlas-cloud-skills 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 45 --> 53
    line [46, 47, 48, 49, 50, 51, 52, 52]
```

2026-11-25 46 → 2026-12-24 52（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `db778d39f6ff` · [字段定义](../../DATASET.md)*
