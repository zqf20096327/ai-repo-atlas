# DobermanCore/Doberman-Core

⭐ 241 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/DobermanCore/Doberman-Core) · [官网](https://pypi.org/project/doberman-core/) · 组织维护

**AI 编程 agent 的运行时工具调用护栏与授权网关**

以 MCP 代理或宿主 hook 形式嵌入 agent 与工具之间的执行路径，对每次工具调用给出 PASS/AUTH/BLOCK 三种判定，拦截危险 shell 命令、密钥外泄、提示注入等动作。两条设计保证：fail closed（不确定即拒绝）与 raise-only（策略只能收紧，放宽需经 TOTP/本地密码等人审）。支持 Claude Code、Codex、OpenClaw、Cursor 及任何 MCP 兼容 agent，提供仪表盘、决策日志、turn gate 与检测基准。pip 安装，本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次工具调用在执行前获得唯一判定：PASS/AUTH/BLOCK
- fail closed 与 raise-only：不确定即拒绝，放宽策略需显式人审与持有因子（TOTP/本地密码）
- 经透明 MCP 代理或宿主 hook 接入，兼容任何 MCP 客户端
- 附带仪表盘、JSONL 决策日志、turn gate 与攻击绕过率/误报率基准

## 适用场景

- 让 Claude Code/Codex 等 agent 在本地安全地执行文件与 shell 操作
- 阻止 agent 泄露 API key 或被注入指令诱导外发数据
- 团队对 agent 高危操作保留人工审批与可导出的审计记录

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **Adaptive Authorization & Runtime Guardrails for AI Coding Agents**
> L22: Doberman sits between the agent and its tools, through a transparent **MCP proxy** or **host hook** (MCP: Model Con
> L66: Doberman guards any MCP-compatible coding agent: pick your agent, run one command, and every tool call

## 星数曲线

```mermaid
xychart-beta
    title "DobermanCore/Doberman-Core 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-21", "2027-01-02"]
    y-axis "stars" 239 --> 242
    line [240, 241, 241]
```

2026-12-04 240 → 2027-01-02 241（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `eeb59391a69d` · [字段定义](../../DATASET.md)*
