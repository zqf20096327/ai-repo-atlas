# Martha-dev-2745/griptape

⭐ 505 · Rust · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/Martha-dev-2745/griptape) · [官网](https://martha-dev-2745.github.io/griptape/) · 组织维护

**面向 Windows 10/11 开发者的 Python AI agent 与工作流框架**

Griptape 为开发者提供 Python 框架用于构建 AI agent 与工作流，采用模块化架构，支持在 Windows 本地运行模型。本 README 以参考页面形式呈现，通过一位将 LLM agent 接入订单跟踪与文档分拣工作流的合同 Python 开发者的访谈，展示其核心概念（Agent、PromptTask、Tool、Pipeline、Workflow）与日常使用方式：先验证裸提示任务，再按需挂接工具，最终可将项目配置为完全离线运行、不依赖 API key。项目由 Griptape, Inc. 维护，MIT 许可。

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

- 提供 Agent、PromptTask、Pipeline、Workflow 等任务结构抽象
- 支持本地模型运行，项目可配置为完全离线、不依赖 API key
- 模块化架构：Tool 按需挂接到任务上

## 适用场景

- 为内部自动化工具构建运行在办公桌面上的 LLM agent
- 将 LLM 接入订单跟踪与文档分拣类工作流
- 在 Windows 本地模型上迭代测试提示任务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: Griptape - Agent Framework for Windows 10/11
> L59: Griptape is an open source project maintained by Griptape, Inc. Model providers and local runtimes referenced here 
> L25: Most mornings start with a prompt I want to test against a local model. I run it through a small `Agent` with a `Pr

## 星数曲线

```mermaid
xychart-beta
    title "Martha-dev-2745/griptape 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 551
    line [44, 181, 265, 371, 434, 505]
```

2026-12-24 44 → 2026-12-30 505（+461）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `917fe7716b4c` · [字段定义](../../DATASET.md)*
