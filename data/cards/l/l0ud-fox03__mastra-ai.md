# l0ud-fox03/mastra-ai

⭐ 434 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/l0ud-fox03/mastra-ai) · [官网](https://l0ud-fox03.github.io/mastra-ai/) · 个人维护

**TypeScript 框架：开发者构建 AI agent、工作流与 RAG**

Mastra AI 是一个开源 TypeScript 框架，用于构建 AI agent、编排工作流和 RAG 管线，内置评估与追踪能力。README 以一位物流软件公司后端工程师的视角展开：通过 Mastra CLI 脚手架生成项目结构（agent、workflow、tools 分目录），在本地 dev playground 中对保存的 prompt 集运行 agent，逐步追踪多步工作流中每步的返回以定位错误工具调用，合并前用带 scorer 的固定测试集评估，最后以普通 TypeScript 部署进现有应用。本仓库为独立撰写的参考页，声明非官方维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 脚手架按 agents/workflows/tools 分目录组织项目
- 逐步 trace 显示多步工作流中每步的返回内容
- 评估集 + scorer 在合并前回归验证 prompt 变更
- 本地 dev playground 对保存 prompt 集重跑 agent

## 适用场景

- 构建客服分诊 agent 与内部文档查询工具
- 编排 LLM 调用与普通 TypeScript 逻辑混合的工作流
- 在合并前用固定测试集防止 prompt 改动导致回归

## 场景标签

`Agent 框架` `RAG` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L1: Mastra AI - TypeScript Agent Framework on Windows 10/11
> L5:  Mastra AI - TypeScript agents, workflow orchestration, RAG pipelines, agent evaluation

## 星数曲线

```mermaid
xychart-beta
    title "l0ud-fox03/mastra-ai 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 7 --> 472
    line [45, 180, 257, 369, 434, 434]
```

2026-12-24 45 → 2026-12-29 434（+389）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `2723415d7b76` · [字段定义](../../DATASET.md)*
