# JoasASantos/NeuroSploit

⭐ 1,730 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/JoasASantos/NeuroSploit) · [官网](https://neurosploitai.github.io/) · 个人维护

**授权渗透测试的 AI agent 框架：规划工作流并出报告**

面向授权进攻性安全测试的 agentic 框架：用户以自然语言描述一次测试任务，规划器生成由专职 agent 组成的工作流，在授权边界内执行并输出仅含可证明结论的报告。提供 Web 控制台（自托管，含聊天、canvas、findings、攻击路径）与 CLI 两种入口，内置 529 个按发现类别组织的 playbook，agent 可调用 nmap、ffuf、sqlmap、impacket 等已安装工具，命令中每个目标主机在执行前都会对照授权范围校验；每次侵入性调用写入 append-only 记录链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- planner 生成专职 agent 工作流，在授权边界内执行
- 529 个 playbook，按发现类别定义证据规则，支持 /skill 指定
- agent 可调用本机已有的 nmap/ffuf/sqlmap/impacket 等工具，主机级范围校验
- 三重检查：授权凭证、目标边界（服务端强制）、append-only 记录链

## 适用场景

- 对授权范围内的主机执行自动化渗透测试流程
- CTF 与红队演练中编排多 agent 执行攻击链
- 以 engagement 为单位记录、审计并复用历史测试发现
- 为移动应用做 APK/IPA 分析与 Frida 动态调试

## 场景标签

`Agent 框架` `多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An agentic offensive framework.** Describe an engagement; a planner designs a workflow of specialist
> L18: |**The web console →**|Plan, gate and watch an engagement. Chat, canvas, findings, attack path, evidence. Self-host
> L86: The built-ins are a floor. Agents run nmap, ffuf, sqlmap, impacket — whatever is installed — through the

## 星数曲线

```mermaid
xychart-beta
    title "JoasASantos/NeuroSploit 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1598 --> 1734
    line [1609, 1614, 1616, 1625, 1631, 1635, 1640, 1641, 1645, 1644, 1649, 1654, 1659, 1670, 1687, 1690, 1691, 1693, 1695, 1696, 1711, 1714, 1723, 1723]
```

2026-12-04 1,609 → 2027-01-02 1,723（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6f3cab536d30` · [字段定义](../../DATASET.md)*
