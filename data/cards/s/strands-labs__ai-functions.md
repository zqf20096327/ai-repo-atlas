# strands-labs/ai-functions

⭐ 358 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/strands-labs/ai-functions) · [官网](https://strandsagents.com) · 组织维护

**供 Python 开发者用 AI agent 执行函数并验证结果的库**

以 Python 库形式提供的 Strands AI Functions：用 @ai_function 装饰器将函数交给 AI agent 求值，通过后置条件（post-conditions）在结果不满足声明时自动重试，并支持 Lean/Python 形式化证明与编译为原生代码的 verified 模块。函数可返回原生 Python 对象（如 DataFrame），支持有状态 AI Thread、多线程团队协作（coordinator/worker）、跨进程分布式执行，以及包装 Claude Code、Kiro、Codex 等外部 agent 运行时。默认模型为 Amazon Bedrock，可配置其他 provider；提供 CLI 与 attach TUI。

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

- 后置条件自校正循环，失败自动重试至 max_attempts
- verified 模块返回 Lean 检查的证明，或将 agent 程序编译为无模型调用的原生代码
- AI Thread 协议：Claude Code、Kiro、Codex 可作为线程加入团队并被编排
- 分布式 coordinator/client 架构与 ai-functions CLI 运行时

## 适用场景

- 在 Python 工作流中用 AI 生成/处理数据并用类型与后置条件验证输出
- 构建多个可互相发现与发消息的 agent 线程团队
- 把外部 agent 运行时（如 Claude Code）接入统一编排协议
- 需要成本感知的多模型选择与失败切换的场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L23: Strands AI Functions is a Python library built around a new abstraction: functions that behave like standard Python
> L43: AI Functions supports all Strands model providers and defaults to Amazon Bedrock (see Configuring Credentials). To 

## 星数曲线

```mermaid
xychart-beta
    title "strands-labs/ai-functions 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-14", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 351 --> 359
    line [352, 353, 354, 355, 357, 358]
```

2026-11-25 352 → 2026-12-24 358（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8bc327a51511` · [字段定义](../../DATASET.md)*
