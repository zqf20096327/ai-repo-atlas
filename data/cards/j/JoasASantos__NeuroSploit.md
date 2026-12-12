# JoasASantos/NeuroSploit

⭐ 1,635 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/JoasASantos/NeuroSploit) · [官网](https://neurosploitai.github.io/) · 个人维护

**给安全团队的自主渗透测试 harness：自动侦察、利用、验证并出报告**

Rust 编写的 CLI 优先自主渗透测试框架：指向目标后自动完成侦察、agent 选择、并行利用、 wire 级证据复核与跨模型投票，产出 HTML/PDF/SARIF 报告与攻击图。支持黑盒、白盒、灰盒、主机、AI/LLM（越狱与提示注入）、移动、容器等多种模式，内置 230+ 工具的 toolbox 与 MCP profiles，可接入 C2 会话。提供 setup.sh/setup.bat 安装器与 Web 控制台。高影响模块默认禁用并要求授权。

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

- 自主运行评估流水线：recon→选 agent→并行利用→wire-check→跨模型投票→报告
- 8 种测试模式含 AI/LLM 安全测试（越狱、提示注入、OWASP LLM Top 10）
- 230+ 工具 toolbox 与运行时可切换的 MCP profiles
- 27 个 LLM 接入通道含 API key、本地与 AWS Bedrock

## 适用场景

- 对授权目标自动执行黑盒 Web/主机安全评估
- 对代码仓库做白盒 SAST 式审查并给出 file:line 证据
- 对 AI 应用做越狱与提示注入测试
- 导出 SARIF 报告接入 CI 代码扫描

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L22: Point it at a target. It runs the security assessment autonomously and hands you a report — recon, exploitation, ch
> L24: **The harness is the pentester, not the model.** A Rust engine runs the methodology: picks specialist agents for wh
> L146: 27 LLM providers supported — API key, local subscription, or AWS Bedrock:

## 星数曲线

```mermaid
xychart-beta
    title "JoasASantos/NeuroSploit 星数(近 23 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1516 --> 1645
    line [1526, 1531, 1534, 1537, 1539, 1545, 1548, 1549, 1550, 1558, 1569, 1573, 1579, 1582, 1588, 1597, 1606, 1609, 1614, 1616, 1625, 1631, 1635]
```

2026-11-13 1,526 → 2026-12-12 1,635（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `5ece8841556d` · [字段定义](../../DATASET.md)*
