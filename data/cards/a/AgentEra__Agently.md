# AgentEra/Agently

⭐ 1,680 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/AgentEra/Agently) · [官网](http://agently.tech) · 个人维护 · 中文 README

**给开发者构建可靠 AI 应用的 Python 运行时框架**

Agently 是一个 Python 编写的 AI 应用运行时框架，提供结构化输出契约、可观测 Action 运行时、不可变 Skill 库、事件驱动的 TriggerFlow 工作流与动态任务图。框架将 provider 配置、prompt 槽位、响应解析、重试校验归一为统一请求契约，使模型切换不需改写业务逻辑。定位为模型应用的工程层，面向需要稳定接口、调试与生产交接的团队。要求 Python >=3.10，4.2 起将要求 3.11+。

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

- 结构化输出由框架层保证：schema 即 prompt、必填字段抽取、解析反馈与校验处理器
- instant 模式在流式输出结束前暴露结构化字段，可用于 UI 更新与 SSE 路由
- TriggerFlow 支持事件、fan-out、暂停/恢复、保存/加载与子流程
- 模型池（model_pool）支持同一应用按 key 切换多个模型

## 适用场景

- 构建助手、内部 copilot、知识工具或 AI 后端 API
- 需要在不同模型 provider 间切换而不改业务代码
- 用事件信号驱动多步骤 GenAI 工作流
- 把模型生成的计划转为可校验的任务图执行

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: # Agently 4.1.4.13 - AI Application Runtime Framework
> L58: - **Model switching should not rewrite business logic** - Agently normalizes provider setup, prompt slots, response
> L99: pip install -U agently

## 星数曲线

```mermaid
xychart-beta
    title "AgentEra/Agently 星数(近 13 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 1670 --> 1682
    line [1671, 1672, 1673, 1674, 1673, 1674, 1675, 1676, 1678, 1679, 1681, 1680, 1680]
```

2026-11-15 1,671 → 2026-12-14 1,680（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `374d43743bdc` · [字段定义](../../DATASET.md)*
