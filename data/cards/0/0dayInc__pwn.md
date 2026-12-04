# 0dayInc/pwn

⭐ 102 · Ruby · MIT · 推送 2026-12-02 · [GitHub](https://github.com/0dayInc/pwn) · [官网](https://github.com/0dayinc/pwn) · 组织维护

**开源 Ruby 攻防安全自动化框架，AI 代理代跑渗透测试工具**

PWN 是一个开源 Ruby 安全自动化工具集，把 OSINT、网络扫描、Web/云测试、硬件与无线电、报告披露等能力封装为可互相组合的 Ruby 模块，提供 67 个 Plugins、48 个 SAST 模块、90 个 AWS 封装与 54 个可执行文件。其上叠加工具调用型 AI 代理（pwn-ai），带反馈学习循环、错误指纹去重、Swarm 多代理与 Vault/沙箱隔离机制，同一套模块可在 REPL、LLM 代理循环、CI 或 cron 中复用。面向红队、渗透测试者与漏洞研究人员，通过 gem 安装并用 pwn setup 检测包管理器配置外部工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具调用型 AI 代理 pwn-ai，支持 6 种 LLM 引擎、13 个代理工具集、87 个可调用工具
- 反馈学习循环：跨会话错误指纹标记 [REPEATING]/[REGRESSED] 并回注修复提示
- Swarm 多代理并行，各 persona 可用不同 LLM 引擎并共享消息总线
- Vault 凭据隔离与 Linux Landlock/seccomp 强制沙箱边界

## 适用场景

- 为红队与渗透测试统一编排原本分散的各类安全 CLI 工具
- 在 CI 中无头运行 AI 代理对代码做 SAST 扫描并汇总发现
- 带凭据与不可信目标的 bug bounty 自动化作业

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L11: PWN (pronounced *pone*, like "own" with a p) is an open-source Ruby toolkit for
> L14: radio, reporting, and disclosure. A **tool-calling AI agent** sits on top and
> L22: 6 LLM engines · 13 agent toolsets · 87 LLM-callable tools.

## 星数曲线

```mermaid
xychart-beta
    title "0dayInc/pwn 星数(近 11 点)"
    x-axis ["2026-11-01", "2026-11-13", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-04"]
    y-axis "stars" 85 --> 103
    line [86, 87, 88, 90, 91, 94, 98, 99, 100, 102, 102]
```

2026-11-01 86 → 2026-12-04 102（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `67c3ce2c79bf` · [字段定义](../../DATASET.md)*
