# MasihMoafi/Elpis

⭐ 54 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/MasihMoafi/Elpis) · [官网](https://elpis.masihmoafi.com/) · 个人维护

**Linux 编码 agent 的管理工具：控制每个 agent 能看到什么**

基于 OpenAI Codex 的 Linux agent harness，提供终端与桌面（Electron）两个应用，共享一个引擎。核心机制：Context Ledger 逐项列出 agent 收到的指令文件与记忆及 token 成本，可逐条取舍；Workflows 由 Mother agent 设计多 agent 团队，按 Kahn 算法分波执行，每个写入者后接检查者；Observability 页记录请求、工具调用与 token 时间线。通过 ChatGPT/Claude 登录或 API key 接入多个模型。目前为 Alpha v0.5.4，仅支持 Linux x86_64，不含模型权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Context Ledger 按 token 成本逐项控制 agent 可见的文件与记忆
- Workflows 支持顺序、并行、Kahn 图分波、递归与投票五种模式，写入后由检查者复审
- 每次请求、工具调用、token 与缓存命中的时间线可观测
- 桌面与终端两应用共享会话与状态，可切换模型不丢上下文

## 适用场景

- 给编码 agent 配置最小可见上下文以控制 token 消耗
- 组织多 agent 团队分工写代码并互相检查
- 在一条会话中切换不同模型供应商而不中断任务

## 场景标签

`多智能体` `编码 Agent` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A coding agent should see only what you chose to show it, and a team of agents should touch only what each was give
> L71: The desktop app is Electron with a Node bridge, which drives each agent over the Agent Client Protocol. No model we

## 星数曲线

```mermaid
xychart-beta
    title "MasihMoafi/Elpis 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-13", "2026-11-14", "2026-12-04"]
    y-axis "stars" 47 --> 55
    line [48, 51, 53, 54, 54]
```

2026-11-01 48 → 2026-12-04 54（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `23da1d35d019` · [字段定义](../../DATASET.md)*
