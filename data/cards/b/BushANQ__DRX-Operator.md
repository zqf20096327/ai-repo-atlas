# BushANQ/DRX-Operator

⭐ 59 · Python · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/BushANQ/DRX-Operator) · 组织维护 · 中文 README

**LLM 驱动的自主红队渗透测试平台（已 EOL）**

Agent-First 架构的自主渗透测试系统：以 LLM Master Agent 为核心，通过 ReAct 循环自主决策并调用工具链执行授权安全测试。内置 30+ 工具、Python/Bash 沙箱、MCP 扩展、五级安全门控与声明式权限引擎、证据驱动的漏洞发现模型及七层上下文压缩管线，SQLite 快照支持会话持久化。仅限授权测试场景；README 声明产品已停止维护，Python 版仅为早期概念验证，后续由 DRX-Operator-Go 接替。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ReAct 五阶段自主决策循环，30+ 内置工具
- 五级安全门控 + allow/ask/deny 声明式权限引擎
- 证据驱动漏洞发现，Finding 需附 Evidence 与置信度
- SQLite 会话快照持久化与 Provider 故障回退链

## 适用场景

- 在书面授权下用 Agent 自动化执行红队测试流程
- 通过 TUI 会话持续运行长时间安全测试任务
- 以 MCP 接入外部工具服务器扩展测试能力

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: An autonomous red-team penetration testing expert system — an **Agent-First**, LLM-driven autonomous security testin
> L16: DRX-Operator is an autonomous penetration testing system built around an **Agent-First architecture**. Unlike tradi
> L18: The terminal interface (TUI) is merely a thin presentation layer. The Agent is a first-class citizen of the system 

## 星数曲线

```mermaid
xychart-beta
    title "BushANQ/DRX-Operator 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 58 --> 60
    line [59, 59]
```

2026-11-20 59 → 2026-12-19 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b5608c47e555` · [字段定义](../../DATASET.md)*
