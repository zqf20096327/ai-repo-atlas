# iblai/base

⭐ 217 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/iblai/base) · [官网](https://ibl.ai/join) · 组织维护

**在 ibl.ai 平台上生成 AI 应用的开发者技能工具包**

ibl.ai/base 提供一组可安装到编码 agent（Claude Code、OpenAI Codex、Cursor 等）的技能，通过 GitHub Spec Kit 从应用描述生成规格、计划与任务，搭建基于 Next.js 的应用，内置 ibl.ai SSO 登录、agent 聊天、用户/组织管理、记忆、分析、计费等预置组件，并配套 @iblai/iblai-js SDK。技能分屏幕组件（iblai-vibe-*）与 REST 无头接口（iblai-api-*）两族，共 169 个，按 start/agents/users/billing/ship 等文件夹组织。运行依赖托管 iblai.app 环境，本地或自托管完整平台需另行联系获取许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- npx skills add 安装 169 个技能，覆盖 start/agents/users/organizations/billing/monetization/analytics/content/ship/security 十类
- 基于 GitHub Spec Kit 的描述→规格→计划→任务应用生成流程
- iblai-vibe-*（UI 组件）与 iblai-api-*（REST 无头）双族技能
- 支持 Claude Code 插件安装，含 SDK 文档 MCP 服务器

## 适用场景

- 从文字描述快速搭建带登录、聊天 agent 和计费的 Next.js 应用
- 在已有应用中添加 ibl.ai 的记忆、分析或计费组件
- 用无头 REST 技能在脚本或 CI 中调用平台功能

## 场景标签

`代码生成` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L22: > **Note:** This toolkit runs against the hosted `iblai.app` environment. If you'd like a license to the full platf
> L37: **1. Install the skills** in the agent you already use.
> L101: Two families in one install: **🖥️ `iblai-vibe-*`** mounts a visual component in

## 星数曲线

```mermaid
xychart-beta
    title "iblai/base 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-17"]
    y-axis "stars" 217 --> 235
    line [234, 222, 221, 220, 221, 222, 221, 218, 218]
```

2026-11-19 234 → 2026-12-17 218（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `995ddd47518d` · [字段定义](../../DATASET.md)*
