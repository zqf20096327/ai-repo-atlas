# alessioricco/Certo

⭐ 12 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/alessioricco/Certo) · [官网](https://github.com/alessioricco/certo/blob/main/docs/README.md) · 个人维护

**不绑定单一模型的编码 Agent 运行层：按任务选模型并自验结果**

基于 OpenHands SDK 构建的编码 Agent harness，运行 Agent 循环并管理其工具、模型选择与限制。核心机制包括：--escalate 按用户定义的模型阶梯逐级切换（模型失败或服务商不可用时移交任务并传递进度）、--auto-model 按任务画像匹配最低成本模型、以及不依赖 AI 的结果核验——Agent 宣称完成时以项目自身的测试、build、lint、typecheck 产出裁决与退出码。要求 Python 3.12+，经 PyPI 安装，云模型运行消耗用户额度并在结束时打印成本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- --escalate 模型阶梯：失败或服务商宕机时移交下一模型并附进度说明
- --auto-model 按任务画像为每个任务选择满足要求的最低成本模型
- 无 AI 参与的结果核验：运行项目真实测试/build/lint/typecheck 并输出裁决与退出码
- certo bench 以隐藏测试测量自有模型与策略的表现

## 适用场景

- 本地模型优先，仅本地无法完成的任务升级到云模型
- 某服务商宕机或限流时自动切换到另一家继续任务
- 对 Agent 声称完成的工作运行自己的测试做独立核验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: Certo is a **coding-agent harness**: the layer around the model that runs the agent, gives it its tools, chooses th
> L105: Certo isn't tied to any provider: the model is one setting, and the same task runs on Ollama, Anthropic, OpenAI, G

## 星数曲线

```mermaid
xychart-beta
    title "alessioricco/Certo 星数(近 7 点)"
    x-axis ["2026-10-23", "2026-10-24", "2026-10-28", "2026-11-06", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4 --> 13
    line [5, 7, 8, 7, 10, 12, 12]
```

2026-10-23 5 → 2026-12-08 12（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `27e377b1fd30` · [字段定义](../../DATASET.md)*
