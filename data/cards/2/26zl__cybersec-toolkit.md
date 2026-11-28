# 26zl/cybersec-toolkit

⭐ 111 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/26zl/cybersec-toolkit) · 个人维护

**为安全从业者一键安装 670+ 工具并由 AI agent 经 MCP 沙箱驱动**

面向 Linux/Termux 的安全工具集：一条命令在 Debian/Ubuntu/Kali/Parrot、Fedora/RHEL、Arch、openSUSE 与 Termux 上安装 670+ 工具（18 模块、15 profile）。核心机制是 MCP 服务器：Claude Code、Codex、Gemini CLI、OpenCode 等客户端经其发现、推荐并执行工具，默认在每会话一次性 Kata Containers VM 中运行，配有 allowlist、参数检查、网络策略、哈希链审计日志与默认关闭的外部目标/脚本执行开关。另含 880 个 agent skills（31 自著、849 策展）覆盖 CTF、渗透、赏金、DFIR、蓝队。安装器不支持 macOS/原生 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令安装 670+ 工具（18 模块、15 profile、12 种安装方式）
- MCP 服务器提供 15 个工具，默认在一次性 Kata VM 沙箱中执行
- 880 个 agent skills 覆盖 CTF、渗透测试、赏金、DFIR、蓝队
- governed execution：allowlist、无 shell 调用、速率限制、哈希链审计日志

## 适用场景

- CTF 比赛中让 AI agent 推荐并运行对应工具链
- 授权渗透测试中在沙箱内对目标做攻击面梳理
- DFIR/蓝队场景下对二进制做分诊分析
- 在 Termux 或已有 Kali/Parrot 机器上补充工具集

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: Cybersec Toolkit by 26zl: the security toolkit AI agents can drive. One command installs 670+ tools, and an MCP ser
> L12: __A security toolkit that AI agents can drive, under rules you set.__ One command installs 670+ security tools on L
> L21: > __What makes it different:__ most toolkits stop at _installing_ tools. Here an AI can also _drive_ them: infer th

## 星数曲线

```mermaid
xychart-beta
    title "26zl/cybersec-toolkit 星数(近 18 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28"]
    y-axis "stars" 77 --> 114
    line [82, 84, 85, 86, 87, 88, 80, 94, 96, 95, 96, 98, 100, 101, 105, 107, 111, 111]
```

2026-10-26 82 → 2026-11-28 111（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `0c821d845520` · [字段定义](../../DATASET.md)*
