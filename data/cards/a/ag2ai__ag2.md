# ag2ai/ag2

⭐ 5,161 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ag2ai/ag2) · [官网](https://ag2.ai) · 组织维护

**构建多智能体协作的开源编程框架，简化 agentic AI 开发研究**

AG2（前身为 AutoGen）是用于构建 AI 智能体并协调多智能体协作解决任务的开源编程框架。核心机制：Agent 为基础构建块，通过 ask() 驱动模型对话；@tool 装饰 Python 函数实现工具调用循环；Network（Hub+类型化通道）编排多智能体协作；支持 human-in-the-loop 暂停确认；提供 KnowledgePlugin 知识存储与 SummarizeCompact 历史压缩等可选原语。经典 autogen.* 命名空间已迁移至 ag2-classic 仓库，v1.0 非向上兼容升级。由来自多个组织的志愿者维护。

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

- Network 编排多智能体，提供 conversation/consulting/discussion/workflow 四种通道
- @tool 工具调用循环：模型决定调用，AG2 执行并回传结果
- Human-in-the-loop：工具内暂停运行向人收集确认或信息
- agent harness：KnowledgePlugin 跨运行记忆与 SummarizeCompact 历史压缩

## 适用场景

- 构建能调用工具与外部 API 的 AI 智能体
- 多智能体协作解决任务（规划者+评审者等模式）
- 需要在流程中引入人工审核确认的自动化工作流
- 需要跨会话持久记忆的对话型智能体

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L37: AG2 is an open-source programming framework for building AI agents and facilitating cooperation among multiple agen
> L96: Minimal dependencies are installed by default. Install the extra that matches your model provider — `ag2[openai]`, 
> L131: - **Agents**: `Agent` is the core building block — it talks to a model provider, calls tools, and returns a reply.

## 星数曲线

```mermaid
xychart-beta
    title "ag2ai/ag2 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5097 --> 5166
    line [5102, 5105, 5107, 5109, 5114, 5117, 5119, 5121, 5122, 5126, 5129, 5131, 5134, 5137, 5139, 5137, 5146, 5148, 5150, 5151, 5152, 5153, 5157, 5159, 5161, 5161]
```

2026-12-04 5,102 → 2027-01-02 5,161（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d49fa2952f4f` · [字段定义](../../DATASET.md)*
