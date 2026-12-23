# iblai/base

⭐ 218 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/iblai/base) · [官网](https://ibl.ai/join) · 组织维护

**ibl.ai 平台的 vibe coding 开发者工具包：技能脚手架生成 AI 应用**

ibl.ai 平台的开发者工具包，以 agent 技能形式分发：在 Claude Code、OpenAI Codex、Cursor 等编码代理中用 npx 安装技能集后，通过斜杠命令从应用描述经 GitHub Spec Kit 生成规格、计划与任务，脚手架出带 SSO 登录、AI 聊天、用户/管理员、自定义数据、记忆、分析、计费的 Next.js 应用（@iblai/iblai-js SDK），并支持部署 URL 与 macOS/Windows/iOS/Android 原生构建。运行依赖托管的 iblai.app 环境，自托管平台代码需另行联系获取许可。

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

- npx skills add 安装技能到已有编码代理（Claude Code/Codex/Cursor 等）
- GitHub Spec Kit 流程：描述→规格→计划→任务，逐项审批后生成代码
- vibe-starter 内置 SSO、agent 聊天、用户/管理区、记忆、分析、计费
- iblai-vibe-*（UI 组件）与 iblai-api-*（REST 无头）两族技能

## 适用场景

- 从一句描述快速脚手架带 AI agent 聊天的全栈应用
- 给已有应用逐步添加 ibl.ai 的登录、记忆、计费等技能
- 构建并部署跨 macOS/Windows/iOS/Android 的应用

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Ship AI-powered apps fast — and run the platform behind them. Backend included.
> L37: **1. Install the skills** in the agent you already use.
> L40: npx skills add iblai/base --all        # Claude Code, OpenAI Codex, Cursor, OpenCode, Copilot …

## 星数曲线

```mermaid
xychart-beta
    title "iblai/base 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 216 --> 223
    line [221, 220, 221, 222, 221, 218, 217, 218, 218]
```

2026-11-24 221 → 2026-12-23 218（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `803d409e4332` · [字段定义](../../DATASET.md)*
