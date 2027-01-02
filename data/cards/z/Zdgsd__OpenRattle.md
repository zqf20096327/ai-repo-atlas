# Zdgsd/OpenRattle

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Zdgsd/OpenRattle) · 个人维护

**面向终端开发者的终端编码代理：把工具错误转化为可验证的回归测试**

基于 Rattle 的独立实验性终端编码代理，核心机制是机器可检查的控制逻辑：每次文件改动需人工逐 diff 审批、工具调用受 call ID 去重与批内预算约束、离线重放历史工具决策并输出 witness JSON。支持 Chat Completions（含流式与非流式 Responses）、Anthropic Messages 子集及可选 Astra/OpenCode 连接；提供 /map、/repair-python、/journal 等工作流与 11 个内置提示技能。当前为 Linux 研究预览，无公开二进制发行版，作者声明未经独立安全评审。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- diff 审批与 /undo 回滚：仅输入 yes 才应用改动
- 工具调用去重与预算控制，离线重放 234/234 示例
- Python 检查基于 Bubblewrap 与 user namespaces 隔离运行
- 内置离线 --tour/--demo 演练，无网络请求

## 适用场景

- 在一次性测试项目中让代理改代码并逐条审批 diff
- 离线复现和审计代理的工具调用决策
- 对比有无控制回路时模型的工具调用行为

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A terminal coding agent that turns tool mistakes into regression tests.
> L88: OpenRattle runs the agent loop and tools. Direct connections support Chat Completions (including `--stream` and com
> L169: ## What the control plane does

## 星数曲线

```mermaid
xychart-beta
    title "Zdgsd/OpenRattle 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `64019ceabfd4` · [字段定义](../../DATASET.md)*
