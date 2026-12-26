# openai/openai-support-agent-demo

⭐ 213 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/openai/openai-support-agent-demo) · 组织维护

**面向客服团队的 HITL 客服 Agent 界面演示**

基于 NextJS 与 OpenAI Responses API 构建的客服场景演示应用，实现客户与人工坐席两个聊天视图：AI 生成建议回复供人工坐席审阅、编辑后发送，敏感操作（如取消订单、重置密码）由人工确认执行。功能包括多轮对话、file search 内置工具、向量库创建与知识库展示、function calling、流式建议与工具调用动作。工具函数为占位实现，不改动真实数据，README 声明非生产可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 客户/坐席双视图聊天界面，AI 建议回复由人工审阅后发送
- file search 内置工具与向量库创建、知识库展示
- 工具调用建议动作需人工确认，非敏感操作可自动执行
- 附 lint/typecheck/单元测试/Playwright 端到端测试流程

## 适用场景

- 搭建需要人工审核 AI 回复的客服机器人原型
- 体验 OpenAI Responses API 与 file search 的集成方式
- 作为自研客服 Agent 项目的代码起点进行定制

## 场景标签

`聊天机器人` `AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L7: This repository contains a NextJS demo app of a Customer Service with a Human in the loop (HITL) use case built on t
> L10: This demo is an example flow where a human agent would be assisted by an AI agent to answer customer questions, whi

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-support-agent-demo 星数(近 6 点)"
    x-axis ["2026-11-14", "2026-11-18", "2026-11-26", "2026-12-05", "2026-12-25", "2026-12-26"]
    y-axis "stars" 206 --> 214
    line [207, 208, 209, 210, 213, 213]
```

2026-11-14 207 → 2026-12-26 213（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `862bef70c39b` · [字段定义](../../DATASET.md)*
