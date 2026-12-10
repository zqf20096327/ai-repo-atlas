# 0dayInc/pwn

⭐ 103 · Ruby · MIT · 推送 2026-12-09 · [GitHub](https://github.com/0dayInc/pwn) · [官网](https://github.com/0dayinc/pwn) · 组织维护

**给红队与渗透测试者的开源安全自动化 Ruby 工具包，附 AI agent**

PWN 是一个开源的 Ruby 攻击性安全自动化工具包，将 OSINT、网络扫描、Web/云测试、硬件与无线电、报告披露等 115 个能力模块整合在同一工作区，可在 REPL、shell/CI、cron 中运行。其上叠加一个可调用工具的 AI agent（pwn-ai），支持 6 种 LLM 引擎、16 组 agent 工具集与多 agent Swarm；带凭据 Vault 加密与 Linux Landlock/seccomp 沙箱边界。通过 gem 安装，`pwn setup` 检测包管理器并安装系统头文件与外部工具，实测于 Kali/Debian/Ubuntu/Fedora/Arch/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 115 个能力模块与 56 个可执行文件整合于单一 Ruby gem
- pwn-ai agent：152 个 LLM 可调用工具、多引擎 Swarm 多 agent、反馈学习循环
- Vault 密文存储与强制 Linux 沙箱边界（Landlock/seccomp）
- pwn setup 按包管理器自动配置能力子集（web/net/sdr 等 profiles）

## 适用场景

- 在一个工作区编写和自动化红队/渗透测试流程
- 用 AI agent 驱动既有安全工具完成侦察与漏洞研究
- 在 CI 中运行 SAST 扫描并以 doctor 退出码做门禁
- 管理测试凭据并隔离不可信目标内容的影响

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L11: PWN (pronounced *pone*, like "own" with a p) is an open-source Ruby toolkit for
> L14: radio, reporting, and disclosure. A **tool-calling AI agent** sits on top and
> L150: PWN is a **single gem** with a built-in post-install doctor/provisioner -

## 星数曲线

```mermaid
xychart-beta
    title "0dayInc/pwn 星数(近 12 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-09", "2026-12-10"]
    y-axis "stars" 85 --> 104
    line [86, 87, 88, 90, 91, 94, 98, 99, 100, 102, 103, 103]
```

2026-11-11 86 → 2026-12-10 103（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `66e7eea0330d` · [字段定义](../../DATASET.md)*
