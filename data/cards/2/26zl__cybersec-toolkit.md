# 26zl/cybersec-toolkit

⭐ 129 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/26zl/cybersec-toolkit) · 个人维护

**一条命令装 670+ 安全工具，MCP 沙箱供 AI 客户端调用**

面向 Linux/Termux 的网络安全工具集：一条命令安装 670+ 工具（18 模块、15 配置档、12 种安装方式），覆盖 Debian/Ubuntu/Kali/Parrot、Fedora/RHEL、Arch、openSUSE 与 Termux。核心机制是 MCP 服务器（15 个工具），让 Claude Code、Codex、Gemini CLI 等 MCP 客户端在默认的一次性 Kata Containers 沙箱 VM 中发现、推荐并执行工具，带 allowlist、参数校验、网络策略与哈希链审计日志；另含 880 个 agent 技能。C2/钓鱼框架默认关闭，需 --include-c2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令安装 670+ 安全工具（18 模块/15 配置档）
- MCP 服务器提供 15 个工具的受治理执行路径
- 默认在带独立内核的一次性 VM 沙箱中运行工具
- 880 个 agent 技能（31 自著 + 849 策展）

## 适用场景

- 在 Kali/Ubuntu 上一键部署 CTF 与渗透测试工具集
- 让 Claude Code 等 AI 客户端在沙箱里安全地跑扫描与取证工具
- 按 blueteam/redteam/DFIR 等配置档组织工具链

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: __A security toolkit that AI agents can drive, under rules you set.__ One command installs 670+ security tools on L
> L17: |MCP server|15 tools for discovery, advice, and governed execution; external targets and script execution are off b
> L48: Two entry points share one tool registry. An __operator__ runs the bash installer to put tools on disk: on the host

## 星数曲线

```mermaid
xychart-beta
    title "26zl/cybersec-toolkit 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 99 --> 131
    line [101, 105, 107, 111, 113, 114, 116, 115, 116, 117, 119, 121, 122, 124, 125, 126, 128, 129, 129]
```

2026-11-23 101 → 2026-12-22 129（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `c872d50a3a09` · [字段定义](../../DATASET.md)*
