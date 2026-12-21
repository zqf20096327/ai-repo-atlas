# AtlasCloudAI/atlas-cloud-skills

⭐ 52 · JavaScript · 推送 2026-12-20 · [GitHub](https://github.com/AtlasCloudAI/atlas-cloud-skills) · [官网](https://www.atlascloud.ai) · 组织维护

**让 Claude Code/Codex/Gemini CLI 调用 300+ 模型的技能包**

面向 AI 编码代理的技能集合：将 Atlas Cloud 的 API 封装为 Claude Code、Codex、Gemini CLI 可安装的 skills，使代理能生成图像、视频、音频、3D 并调用 LLM 聊天。包含 atlas-cloud 主技能（API 参考、MCP 工具文档、Python/Node/cURL 模板）、Seedance 视频子技能与模型无关的视频提示词规范技能。通过 npx 一行安装或复制到 ~/.claude/skills/，需配置 ATLASCLOUD_API_KEY；另提供 MCP Server 安装路径与 25 个工作流示例。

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

- atlas-cloud 技能文档化全部 MCP 工具（模型发现、计费前报价、生成、资产库、余额查询）
- seedance-2-5-skill 提供镜头规划、参考资产分配与跨镜头一致性工作流
- universal-video-prompt-skill 将提示词规范与模型方言分离，支持跨模型迁移并报告降级
- 参考文档提供英文与简体中文双语，中文请求有专用工作流

## 适用场景

- 在编码代理里直接生成产品渲染图与短视频广告
- 用同一份提示词规范在多个视频模型间跑对比矩阵
- 让 Claude Code 通过 MCP 工具搜索、调用与取消模型生成任务

## 场景标签

`图像生成` `视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L15: Use Atlas Cloud's 300+ image / video / LLM models inside Claude Code, Codex, Gemini CLI, and other AI coding agents
> L43: ### atlas-cloud
> L48: - Every Atlas MCP tool documented, with which clients get which: model discovery (`atlas_list_models`, including re

## 星数曲线

```mermaid
xychart-beta
    title "AtlasCloudAI/atlas-cloud-skills 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-21"]
    y-axis "stars" 45 --> 53
    line [46, 47, 48, 49, 50, 51, 52]
```

2026-11-22 46 → 2026-12-21 52（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0a1d5965258a` · [字段定义](../../DATASET.md)*
