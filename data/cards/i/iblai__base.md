# iblai/base

⭐ 218 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/iblai/base) · [官网](https://ibl.ai/join) · 组织维护

**在 ibl.ai 平台上用编程 agent 快速搭建 AI 应用的开发者工具包**

面向使用 Claude Code、OpenAI Codex、Cursor 等编程 agent 的开发者：通过 npx 安装一组 agent 技能（vibe-ui 组件与 headless REST 两族），从自然语言描述经 GitHub Spec Kit 生成规格、计划与任务后，脚手架出带 ibl.ai SSO 登录、AI 聊天、用户/组织管理、记忆、分析、计费的 Next.js 应用，并可部署为网页及 macOS/Windows/iOS/Android 应用。工具包依赖托管 iblai.app 环境运行；本地或自托管完整平台代码需另行联系获取许可。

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

- npx skills add 一次安装全部技能，支持 Claude Code、Codex、Cursor 等多种编程 agent
- GitHub Spec Kit 工作流：描述→规格→计划→任务，逐项审批后生成代码
- 两类技能族：iblai-vibe-* 挂载可视化组件，iblai-api-* 以 REST 无头调用
- 脚手架内置 SSO、用户/管理员区、记忆、分析、计费与 Vitest/Playwright 测试

## 适用场景

- 从零搭一个带用户体系和计费的 AI 聊天应用
- 给已有应用补上 agent 聊天、记忆或分析等单个能力
- 无自建数据库，把用户与组织数据存在 ibl.ai 平台
- 以无头 REST 方式在脚本或 CI 中调用平台功能

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L37: **1. Install the skills** in the agent you already use.
> L101: Two families in one install: **🖥️ `iblai-vibe-*`** mounts a visual component in
> L22: > **Note:** This toolkit runs against the hosted `iblai.app` environment. If you'd like a license to the full platf

## 星数曲线

```mermaid
xychart-beta
    title "iblai/base 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-10"]
    y-axis "stars" 217 --> 235
    line [234, 222, 221, 220, 221, 222, 221, 218, 218]
```

2026-11-19 234 → 2026-12-10 218（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c2e8370a8af6` · [字段定义](../../DATASET.md)*
