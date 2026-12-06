# framerslab/agentos

⭐ 693 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/framerslab/agentos) · [官网](https://docs.agentos.sh) · 组织维护

**TypeScript AI agent 框架：认知记忆、工具锻造与多智能体编排**

面向开发者的开源 TypeScript agent 框架，提供持久认知记忆（8 种机制、艾宾浩斯衰减）、可选 HEXACO 人格向量、运行时工具锻造（agent 生成 JS 函数经测试与 LLM 评审后加入工具列表，在 node:vm 或 QuickJS WebAssembly 中运行）、GMI 运行时（人格、情绪、推理轨迹）、7 种多智能体编排策略、RAG 管线、护栏与 37 个平台通道适配器。npm 安装，Apache-2.0 许可，公布 LongMemEval-S/M 复现基准结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久认知记忆：8 种机制含再巩固、检索诱发遗忘、来源置信衰减
- 运行时工具锻造：生成的代码经测试与 LLM 评审后进入工具列表，node:vm/QuickJS 沙箱执行
- GMI 运行时：每会话人格、情绪加权记忆、情绪触发元提示与推理轨迹
- 13 个 LLM 提供商接口、7 种向量后端 RAG 管线、37 个通道适配器

## 适用场景

- 构建需要跨会话长期记忆的对话 agent
- 搭建多智能体团队协作与工作流编排（DAG/图/任务）
- 让 agent 在受控沙箱中自行生成并验证新工具
- 为 agent 接入 Telegram/Discord/Slack 等多平台通道

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: # **AgentOS** · TypeScript AI Agent Framework
> L23: AgentOS is an open-source TypeScript framework for AI agents that **remember, adapt, and write their own tools**.
> L119: |**LLM Providers**|13 (11 by API key or base URL + 2 local CLI): OpenAI, Anthropic, Gemini, Groq, Ollama, OpenRout

## 星数曲线

```mermaid
xychart-beta
    title "framerslab/agentos 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-06"]
    y-axis "stars" 680 --> 694
    line [681, 685, 686, 687, 688, 689, 690, 691, 693, 692, 693, 693]
```

2026-11-06 681 → 2026-12-06 693（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f540592f5c6c` · [字段定义](../../DATASET.md)*
