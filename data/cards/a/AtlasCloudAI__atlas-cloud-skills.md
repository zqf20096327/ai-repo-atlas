# AtlasCloudAI/atlas-cloud-skills

⭐ 52 · JavaScript · 推送 2026-12-26 · [GitHub](https://github.com/AtlasCloudAI/atlas-cloud-skills) · [官网](https://www.atlascloud.ai) · 组织维护 · 中文 README

**让 AI 编码 agent 调用 300+ 图像/视频/LLM 模型的技能包**

Atlas Cloud 提供的 agent 技能集合，安装到 Claude Code、Codex、Gemini CLI 等编码 agent 后，可通过其 API 调用 597 个在线模型，生成图像、视频、音频并执行 LLM 对话。包含覆盖 API 参考与 MCP 工具文档的 atlas-cloud 主技能、Seedance 分镜子技能，以及将 prompt 规范与模型方言分离的跨模型通用技能；通过 npx 一行命令或 shell 脚本安装，需配置 Atlas Cloud API key，接口 OpenAI 兼容。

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

- atlas-cloud 技能内嵌图像/视频/LLM/上传/资产生成的 API 参考与 MCP 工具文档
- 25 个预置工作流 recipe（商品广告、角色多镜头剧、竖屏剪辑等）
- universal-video-prompt-skill 将 prompt 规范与模型方言分离，支持跨模型复用与降级报告
- 中英双语参考文档，中文请求走专用工作流

## 适用场景

- 在 Claude Code 里直接生成产品图或短视频
- 让编码 agent 调用 LLM 完成对话与转写任务
- 为多模型对比构建只差方言的 prompt 规范

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L15: Use Atlas Cloud's 300+ image / video / LLM models inside Claude Code, Codex, Gemini CLI, and other AI coding agents
> L48: - Every Atlas MCP tool documented, with which clients get which: model discovery (`atlas_list_models`, including re
> L82: npx skills add AtlasCloudAI/atlas-cloud-skills

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/atlas-cloud-skills 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 45 --> 53
    line [46, 47, 48, 49, 50, 51, 52, 52]
```

2026-11-27 46 → 2026-12-26 52（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8bb6c397e158` · [字段定义](../../DATASET.md)*
