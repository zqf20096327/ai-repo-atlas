# ohackercego/blacktex

⭐ 38 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ohackercego/blacktex) · [官网](https://juanmathewsrebellosantos.com/) · 个人维护

**给红队人员的自主渗透测试 agent**

面向红队人员的自主渗透测试 agent，由三部分组成：Blacktex Agent 提供运行时（agent 循环、记忆、347 个技能、Web 界面与 Telegram/Discord/WhatsApp 网关），ARTEX 提供方法论（资产与探索双图、planner 发射 intent、worker 执行并附证据），Decepticon 提供编排（专家 agent、隔离沙箱、以文档存储的 RoE）。授权层由操作者以 allow/deny/ask 规则编写；目标以 PoC 复现作为结论确认，报告输出 Markdown/JSON/CSV/SARIF。安装走脚本或 git clone，通过 curl 一行命令完成。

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

- planner/worker 双图结构：intent 分发、结果与 SHA-256 哈希证据回写
- 43 个 blacktex_* 工具，含 SQLi/时序注入的代码级验证与 SARIF 报告
- allow/deny/ask 自定义授权规则，ask 规则可在 Web 聊天中审批
- engagement 运行于后台 daemon，受 token 预算约束，支持中途转向

## 适用场景

- 给定目标与目标后自动执行侦察、探测与漏洞验证流程
- 将每次与目标的交互记录为带哈希的证据并生成渗透报告
- 通过 Web 聊天实时介入正在运行的测试并调整方向

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L1: Blacktex — an autonomous pentesting agent.
> L5: Give it a target and an objective. It plans the work, executes it through specialist agents, records every exchange 
> L7: It is built on three projects. The Blacktex Agent provides the runtime: agent loop, memory, skills, a web surface an

## 星数曲线

```mermaid
xychart-beta
    title "ohackercego/blacktex 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1 --> 37
    line [4, 34, 34]
```

2026-12-31 4 → 2027-01-02 34（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `88a916ceef5a` · [字段定义](../../DATASET.md)*
