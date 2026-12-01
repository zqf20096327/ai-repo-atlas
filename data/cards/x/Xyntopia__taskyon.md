# Xyntopia/taskyon

⭐ 56 · TypeScript · MIT · 推送 2026-10-25 · [GitHub](https://github.com/Xyntopia/taskyon) · [官网](https://taskyon.space) · 个人维护

**面向研究者的浏览器端 Chat/Agent/任务树混合设计自动化工具**

本地优先的 AI 辅助研究工具，围绕任务树组织对话：每条消息可成为可导航的任务节点，记录问题、证据、参数与输出，支持检查、回放、参数化改写与 fork。提供工具执行、浏览器研究编排（网页搜索/抓取/MCP 浏览器工具）、沙箱代码执行、文件附件、MathJax/Mermaid 渲染，任务可调用 OpenAI 兼容或自托管模型端点。面向做技术设计工作、希望把成功流程变成可复用工作流的用户。通过托管站点 taskyon.space 或本地 yarn 开发环境使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务树结构：消息成为可检查、可回放、可 fork 的节点
- 本地优先：数据与任务状态默认保存在本地
- 支持 OpenAI 兼容、托管或自托管模型端点
- 沙箱化 JavaScript/Python 风格工作流代码执行

## 适用场景

- 把一次成功的调研/设计过程保存成可复用工作流
- 编排网页搜索、抓取与工具调用的研究分支
- 在本地保存数据的前提下使用生成式 AI 做任务管理

## 场景标签

`工作流自动化` `聊天机器人` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L7: Taskyon is an open-source, local-first design automation system for AI-assisted research, tool use,
> L74: - **Task-based conversations**: each message can become a task node in a navigable tree.
> L85: - **LLM provider flexibility**: use OpenAI-compatible, hosted, or self-hosted model endpoints.

## 星数曲线

```mermaid
xychart-beta
    title "Xyntopia/taskyon 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-16", "2026-11-28", "2026-12-01"]
    y-axis "stars" 54 --> 57
    line [56, 55, 56, 56]
```

2026-10-29 56 → 2026-12-01 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `2668798b6a70` · [字段定义](../../DATASET.md)*
