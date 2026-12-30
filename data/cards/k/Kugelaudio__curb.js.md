# Kugelaudio/curb.js

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Kugelaudio/curb.js) · [官网](https://curbjs.com) · 组织维护

**用 React 组件构建语音 Agent 的框架**

curb.js 是一个语音 Agent 框架：开发者用 React 组件定义 Agent 的系统提示、工具、知识与技能，Curb 负责语音转写、LLM 请求、语音合成、轮次与打断处理。技能按需加载以控制提示词体积，支持用 Claude Code 或 Cursor 等编码 Agent 通过 AGENTS.md 与 CLI 命令改进 Agent。默认在 KugelAudio 云上运行三个模型环节，也可用自有 LiveKit 自托管；需 Node.js 22.12+，API 仍在变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- React 组件即提示词：状态变化实时改变发给模型的指令与工具
- 技能按需加载，50 个技能仍保持小提示词
- 语音转写、LLM、语音合成可在 <Agent> 上单行替换
- 提供 curb check/say/test 等 CLI 用于调试与对话测试

## 适用场景

- 为自行车修理店等业务搭建电话语音接待 Agent
- 让编码 Agent 根据真实通话记录迭代改进语音 Agent
- 在自有服务器上通过 LiveKit 自托管语音 Agent

## 场景标签

`语音 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L42: import { Agent, GlobalTools, Skill, Skills, SystemPrompt, Tool, defineAgent, z } from "curb";
> L96: - speech-to-text, the LLM and text-to-speech, each swappable in one line
> L131: Every provider is a prop. Speech-to-text, the LLM and text-to-speech are set on `<Agent>`,

## 星数曲线

```mermaid
xychart-beta
    title "Kugelaudio/curb.js 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-30"]
    y-axis "stars" 10 --> 16
    line [11, 12, 13, 15, 15]
```

2026-12-01 11 → 2026-12-30 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9f2507c27b3e` · [字段定义](../../DATASET.md)*
