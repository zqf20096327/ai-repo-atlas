# Productive-Superintelligence/lllm

⭐ 98 · Python · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/Productive-Superintelligence/lllm) · [官网](https://lllm.one/) · 组织维护

**面向开发者的轻量模块化 LLM agentic 系统构建框架**

LLLM 是构建 agentic 系统的 Python 框架：以 Tactic 为程序单元、Agent 为调用循环、Prompt 为带解析器与工具的模板、Dialog 为可 fork/replay 的树状历史；配置通过 lllm.toml 与 YAML 声明式发现，类型校验基于 Pydantic。Tactic 可作为类型化服务边界经 lllm serve 以 HTTP 暴露，RemoteTactic 远程调用，并向 KV-cache 感知 serving 栈传递推理提示。附带包格式与本地 hub，支持 create/serve/publish 等命令；sssn（channels）与 aaax（shell）为独立实验性包。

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

- Tactic/Agent/Prompt/Dialog 四层抽象，agent 循环不隐藏、可逐轮检查
- 声明式配置：prompts/tools/proxies/agents 从 lllm.toml 与 YAML 按 key 发现
- lllm serve 将 tactic 以统一 HTTP 接口（/run、/stream、/info）提供服务
- lllm.toml 包格式与本地 hub，支持 validate 与 publish

## 适用场景

- 搭建需要分解任务、调用多工具并执行代码的 agent 系统
- 将 tactic 作为服务边界部署并通过 RemoteTactic 远程组合
- 在研究或生产系统中对 agent 循环进行逐轮定制与调试

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: LLLM is a lightweight framework for building advanced agentic systems: the
> L8: hiding the agent loop, it gives you small, plain abstractions for every part
> L40: give agents an API surface they can program against (`run_python`,

## 星数曲线

```mermaid
xychart-beta
    title "Productive-Superintelligence/lllm 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-20", "2026-12-23"]
    y-axis "stars" 97 --> 100
    line [99, 98, 98]
```

2026-11-24 99 → 2026-12-23 98（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `3f5cf7ffab38` · [字段定义](../../DATASET.md)*
