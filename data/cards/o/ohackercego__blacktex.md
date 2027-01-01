# ohackercego/blacktex

⭐ 34 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ohackercego/blacktex) · [官网](https://juanmathewsrebellosantos.com/) · 个人维护

**面向红队人员的自主渗透测试 Agent**

基于 Hermes Agent（运行时）、ARTEX（方法学：资产/探索双图、planner 发射 intent、worker 执行并附证据）与 Decepticon（编排：专家 agent、沙箱、RoE 文档化）构建的自主渗透测试 agent。用户给出目标与任务后，它规划并在后台 daemon 中执行，每条目标响应以 SHA-256 哈希记录为证据，结论须有可复现 PoC 才算确认。提供 web 界面、CLI、43 个 agent 工具与 347 技能；授权层由用户以 allow/deny/ask 规则编写。脚本安装，模型由用户自选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- planner/worker 双图驱动、后台 daemon 执行、token 预算控制的任务引擎
- 43 个 blacktex_* agent 工具，含 SQLi/时序验证、竞态、 smuggle/去同步探测
- 证据纪律：目标响应哈希存证，发现须经当前运行中复现的 PoC 才确认
- web 界面支持流式输出、中途转向（steering）、审批卡片与历史会话

## 适用场景

- 给红队 agent 下达渗透目标，让其自主规划侦察与验证并产出报告
- 在 web 聊天中实时审批或转向正在运行的攻击任务
- 对发现做代码级验证（SQLi、时序注入）并生成 SARIF/Markdown 报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L1: Blacktex — an autonomous pentesting agent.
> L5: Give it a target and an objective. It plans the work, executes it through specialist agents, records every exchange 
> L7: It is built on three projects. The Hermes Agent provides the runtime: agent loop, memory, skills, a web surface and 

## 星数曲线

```mermaid
xychart-beta
    title "ohackercego/blacktex 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 1 --> 37
    line [4, 34]
```

2026-12-31 4 → 2027-01-01 34（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `108a77abd3bc` · [字段定义](../../DATASET.md)*
