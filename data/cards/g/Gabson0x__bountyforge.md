# Gabson0x/bountyforge

⭐ 476 · Python · 推送 2026-12-18 · [GitHub](https://github.com/Gabson0x/bountyforge) · [官网](https://bountyforge.xyz) · 个人维护

**Claude Code 漏洞赏金技能：8 个并行安全代理审计并出报告**

面向 Claude Code 的漏洞赏金/安全审计技能：并行启动 8 个专项代理（Web/API、智能合约、访问控制、业务逻辑、密码学、竞态、经济安全、侦察），对授权目标执行审计；发现经去重、四道验证门（可反驳/可达/触发/影响）与 CVSS 3.1 评分后生成 HackerOne、Bugcrowd、Intigriti、Immunefi 格式报告。支持 EVM/Move/Solana/TRON 合约、on-chain 地址与 Web/API 目标；启用代码执行后可调度 nmap、sqlmap、ffuf 等本地工具。仅限授权范围内使用。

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

- 8 个并行安全代理，覆盖 Web/API 与多链智能合约审计
- 四道验证门（Refutation/Reachability/Trigger/Impact）过滤误报
- 输出适配 HackerOne/Bugcrowd/Intigriti/Immunefi 平台格式
- 可编排 nmap、sqlmap、zap 等本地 CLI 工具，另提供 bountyforge.xyz 云端沙箱

## 适用场景

- 对授权的智能合约或仓库执行漏洞审计并按 Immunefi 格式出报告
- 对 Web/API 目标批量探测 IDOR、SSRF、SQLi 等漏洞类型
- 将已确认发现转成 CVSS 3.1 向量与平台可提交报告

## 场景标签

`网络安全` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18: > All-round bug bounty skill for Claude Code — parallelized agents for smart contract audits (EVM, Move, Solana, TR
> L26: Bounty Forge spins up **8 specialized security agents in parallel**, each attacking a different surface of your tar
> L167: > **⚠️ Authorization & scope — read first.** Only run BountyForge against targets you are **explicitly authorized*

## 星数曲线

```mermaid
xychart-beta
    title "Gabson0x/bountyforge 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-20"]
    y-axis "stars" 462 --> 477
    line [464, 465, 464, 463, 464, 466, 469, 471, 472, 476]
```

2026-11-21 464 → 2026-12-20 476（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `cf25861cfa62` · [字段定义](../../DATASET.md)*
