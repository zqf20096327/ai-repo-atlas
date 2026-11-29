# panguard-ai/panguard-ai

⭐ 69 · TypeScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/panguard-ai/panguard-ai) · [官网](https://panguard.ai) · 个人维护 · 中文 README

**给 AI agent 的本地防火墙：安装前扫描 skill 与 MCP，运行时拦截工具调用**

PanGuard 是运行在用户机器上的 AI agent 安全防护工具：pga up 检测已装平台并扫描已安装 skill/MCP server（基于 MIT 许可的开放 ATR 规则，regex+AST 确定性检测，<50ms）；对内置工具调用（Bash/Edit/Write/WebFetch）以 hook 检查并输出 allow/ask/deny，经 MCP proxy 检查对被包裹 server 的调用，并提供本地 dashboard 与一键隔离。检测层 A/B 本地执行并可离线运行，可选 LLM 二审仅标记不自动拦截；SARIF 输出可作 CI 门禁。支持 Claude Code、Cursor、Codex、Gem CLI、Cline、Windsurf 等宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- pga scan 安装前扫描 skill/MCP，发现威胁时以非零码退出供 CI 门禁（SARIF 2.1.0）
- hook 检查内置工具调用，MCP proxy 检查对 MCP server 的调用，输出 allow/ask/deny
- 确定性检测（regex/AST+ATR 规则+本机启发式）在设备上运行，<50ms，可离线工作
- 本地 dashboard 实时状态与一键隔离；规则提案在本机脱敏后经 GitHub issue 提交

## 适用场景

- 从注册表安装 skill 前先做安全扫描
- 给团队的 CI 加一道恶意 skill 合并门禁
- 让本机 agent 调用工具时被防火墙逐一检查
- 安全工程师需要可执行的 Sigma 式 agent 检测标准

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L15: PanGuard is that check. One command scans every skill your agents installed against the open **ATR** rules, puts a 
> L31: - **Pre-install scan** — `pga scan` audits a skill or MCP server against the ATR rules in seconds, and **exits non-
> L32: - **Tool-call hook** — before an agent runs one of its _own_ built-in tools (Bash / Edit / Write / WebFetch), a hoo

## 星数曲线

```mermaid
xychart-beta
    title "panguard-ai/panguard-ai 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-19", "2026-11-29"]
    y-axis "stars" 64 --> 70
    line [66, 65, 66, 65, 67, 68, 69, 69]
```

2026-10-27 66 → 2026-11-29 69（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9b488c5e8916` · [字段定义](../../DATASET.md)*
