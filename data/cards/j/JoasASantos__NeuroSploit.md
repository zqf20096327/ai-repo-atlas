# JoasASantos/NeuroSploit

⭐ 1,691 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/JoasASantos/NeuroSploit) · [官网](https://neurosploitai.github.io/) · 个人维护

**面向授权安全评估的自主渗透测试框架（Rust CLI）**

以 Rust 编写的自主渗透测试框架：指向目标后自动完成侦察、利用、验证链与报告生成，无需逐步人工驱动。核心机制是多专业 agent 并行执行、对每个发现做线上重放验证（wire-check）、第二模型交叉投票确认；支持黑盒/白盒/灰盒/主机/LLM/移动/容器七种模式，内置 230+ 工具箱与 MCP 运行时配置切换（浏览器、C2、AD、云）。高影响模块默认关闭并由操作员检查点管控，输出含 SARIF、HTML/PDF 报告与攻击图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 引擎编排多 agent 并行渗透流程，LLM 仅作为执行端
- 每个发现经线上重放验证 + 跨模型投票，降低误报
- 28 个 LLM 提供商支持，含本地运行时与多模型投票
- 230+ 工具集成与 MCP 配置运行时切换（C2/AD/云/移动）

## 适用场景

- 对授权目标自动执行侦察到利用的完整安全评估
- 对代码仓库做白盒 SAST 审查并给出 file:line 证据
- 对 AI 应用做越狱与提示注入测试（OWASP LLM Top 10）
- 输出 SARIF/HTML/PDF 报告用于 CI 与合规留档

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Autonomous penetration-testing harness — Rust, multi-model, CLI-first.**
> L22: Point it at a target. It runs the security assessment autonomously and hands you a report — recon, exploitation, ch
> L146: 28 LLM providers supported — API key, local subscription, or AWS Bedrock:

## 星数曲线

```mermaid
xychart-beta
    title "JoasASantos/NeuroSploit 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1545 --> 1703
    line [1558, 1569, 1573, 1579, 1582, 1588, 1597, 1606, 1609, 1614, 1616, 1625, 1631, 1635, 1640, 1641, 1645, 1644, 1649, 1654, 1659, 1670, 1687, 1690]
```

2026-11-25 1,558 → 2026-12-24 1,690（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `dee566a3eb5e` · [字段定义](../../DATASET.md)*
