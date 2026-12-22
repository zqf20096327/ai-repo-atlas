# intelligentnode/Intelli

⭐ 55 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/intelligentnode/Intelli) · [官网](https://intellinode.ai) · 组织维护

**统一接入多模型的聊天机器人与 AI Agent 工作流框架**

Python 框架，用于创建聊天机器人与 AI agent 工作流：通过统一访问层接入 OpenAI、LLaMA、deepseek、Stable Diffusion、Mistral 等模型，并支持 MCP 协议。架构分三层：wrapper 层提供对模型的低层访问，controller 层统一不同模型的输入格式，function 层提供按用例扩展的抽象功能；Flows 支持多 agent 串联或异步图执行，Vibe Agents 可从意图生成 agent 图。附带编码 agent（编辑-运行测试-迭代循环）与计算机/浏览器操作 agent。以 pip 包发布，并提供 Claude Code 插件与 Codex 安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一访问层接入 OpenAI、LLaMA、deepseek、Stable Diffusion、Mistral 等模型
- Flows 支持多模型任务序列，图结构支持异步多路径
- Vibe Agents 从自然语言意图生成 agent 图
- MCP 服务端与客户端示例（计算器、DataFrame）

## 适用场景

- 切换多个聊天模型提供商而不改业务代码
- 构建由不同 AI 模型分担任务的多步骤工作流
- 让编码 agent 对仓库执行编辑-测试-迭代任务
- 以最少代码改动切换图像生成模型

## 场景标签

`多智能体` `编码 Agent` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L14: A framework for creating chatbots and AI agent workflows. It enables seamless integration with multiple AI models, 
> L128: - **The wrapper layer** provides low-level access to the latest AI models.
> L131: - **Flows**: create a flow of ai agents working toward user tasks.

## 星数曲线

```mermaid
xychart-beta
    title "intelligentnode/Intelli 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-22"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-11-23 54 → 2026-12-22 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ead5228d6cd5` · [字段定义](../../DATASET.md)*
