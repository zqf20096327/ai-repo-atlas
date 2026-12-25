# Gabson0x/bountyforge

⭐ 477 · Python · 推送 2026-12-20 · [GitHub](https://github.com/Gabson0x/bountyforge) · [官网](https://bountyforge.xyz) · 个人维护

**给 Claude Code 用户的并行安全审计/漏洞赏金技能**

面向 Claude Code 的 bug bounty 技能：并行启动 8 个专项安全 agent（Web/API、智能合约、访问控制、业务逻辑、密码学、竞态、经济安全、侦察），对目标做审计，发现项经去重、四道验证门（反驳/可达/触发/影响）与 CVSS 打分后生成 HackerOne/Bugcrowd/Intigriti/Immunefi 格式报告。启用本地执行时可编排 nmap、sqlmap 等本地 CLI 工具；可选 MCP 服务器提供 Solidity 扫描；另有托管沙箱服务 bountyforge.xyz。明确要求仅在授权范围内使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个专项安全 agent 并行运行，发现项去重并经四道验证门评估
- 覆盖 EVM、Move/Aptos、Solana、TRON 智能合约及 Web/API 漏洞类
- 输出 HackerOne/Bugcrowd/Intigriti/Immunefi 平台格式报告与 CVSS 3.1 向量
- 可编排本地 CLI 工具（nmap、ffuf、sqlmap、zap 等），并提供 Firecracker microVM 云沙箱

## 适用场景

- 对授权范围内的智能合约或 Web/API 目标做漏洞挖掘
- 将确认的漏洞整理成漏洞赏金平台的提交报告
- 编排本地安全扫描工具辅助审计流程

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18: > All-round bug bounty skill for Claude Code — parallelized agents for smart contract audits (EVM, Move, Solana, TR
> L26: Bounty Forge spins up **8 specialized security agents in parallel**, each attacking a different surface of your tar
> L41: **Local tooling:** When Claude Code execution is enabled, BountyForge can orchestrate local CLI tools like `nmap`, 

## 星数曲线

```mermaid
xychart-beta
    title "Gabson0x/bountyforge 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 462 --> 479
    line [465, 464, 463, 464, 466, 469, 471, 472, 476, 477, 478, 477, 477]
```

2026-11-26 465 → 2026-12-25 477（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `2380b3689257` · [字段定义](../../DATASET.md)*
