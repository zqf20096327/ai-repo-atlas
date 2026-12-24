# iblai/base

⭐ 218 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/iblai/base) · [官网](https://ibl.ai/join) · 组织维护

**开发者工具包：用 AI 编码代理在 ibl.ai 平台上搭建 AI 应用**

提供一套 Claude Code 格式的技能包，通过 npx 安装到用户已有的编码代理（Claude Code、OpenAI Codex、Cursor 等）中，按 Spec Kit 流程从应用描述生成规格、计划与任务，脚手架出带 SSO 登录、AI agent 对话、用户/管理员体系、记忆、通知、分析与计费的 Next.js 应用。运行依赖 ibl.ai 托管环境 iblai.app；本地或自托管完整平台代码需另行联系获取许可。技能分界面组件（vibe-*）与 REST 无界面（api-*）两族，共 170 余个。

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

- npx skills add 一条命令为多种编码代理安装技能
- 每个功能提供界面组件与 REST 无界面两种技能形态
- 脚手架内置 SSO、agent 对话、记忆、分析、计费
- 支持构建 macOS/Windows/iOS/Android 应用

## 适用场景

- 用对话式流程生成带后端的 AI 应用起点工程
- 在已有应用中按需加入 ibl.ai 的记忆或分析能力
- 为组织搭建用户可登录并对话 agent 的网站与移动应用

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L22: > **Note:** This toolkit runs against the hosted `iblai.app` environment. If you'd like a license to the full platf
> L37: **1. Install the skills** in the agent you already use.
> L101: Two families in one install: **🖥️ `iblai-vibe-*`** mounts a visual component in

## 星数曲线

```mermaid
xychart-beta
    title "iblai/base 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 216 --> 223
    line [220, 221, 222, 221, 218, 217, 218, 218]
```

2026-11-25 220 → 2026-12-24 218（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9363eeb92402` · [字段定义](../../DATASET.md)*
