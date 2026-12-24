# six2dez/burp-ai-agent

⭐ 1,628 · Kotlin · MIT · 推送 2026-10-21 · [GitHub](https://github.com/six2dez/burp-ai-agent) · [官网](https://burp-ai-agent.six2dez.com/) · 个人维护

**Burp Suite 的 AI 集成扩展：多后端模型分析与 MCP 扫描**

Burp Suite 的 Java 扩展（原名 Burp AI Agent），把 AI 接入渗透测试流程：支持 Burp AI 内置后端、Ollama/LM Studio 本地模型、Anthropic/Perplexity/NVIDIA NIM 等云 API 及多个 CLI 后端；提供 59 个 MCP 工具让 Claude Desktop 等 MCP 客户端驱动 Burp，覆盖 62 类漏洞的被动/主动 AI 扫描。含 3 档隐私模式（敏感数据出站前脱敏）、工具调用人工确认、SHA-256 审计日志。以 JAR 包从 Releases 安装加载，或用 Java 21 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 种 AI 后端（本地 HTTP、云 API、CLI 三类）
- 59 个 MCP 工具供 Claude Desktop 等客户端驱动 Burp，可限定仅访问范围内目标
- 62 类漏洞的被动/主动 AI 扫描（扫描器默认关闭，主动操作需确认）
- STRICT/BALANCED/OFF 三档隐私模式与 opt-in JSONL 审计日志

## 适用场景

- 在 Burp 中右键让 AI 分析抓到的 HTTP 请求
- 用 Claude Desktop 等 MCP 客户端自动驱动 Burp 做安全测试
- 接入本地 Ollama 模型分析流量而不外发数据
- 对目标站做 AI 辅助的被动漏洞扫描

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: Custom AI Agent is an extension for Burp Suite that integrates AI into your security workflow. Use local models or c
> L93: - **12 AI Backends** — Burp AI (built-in), Anthropic, Ollama, LM Studio, NVIDIA NIM, Perplexity, Generic OpenAI-com
> L94: - **59 MCP Tools** — Let Claude Desktop (or any MCP client) drive Burp autonomously (8 extension-native AI tools in

## 星数曲线

```mermaid
xychart-beta
    title "six2dez/burp-ai-agent 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1595 --> 1631
    line [1598, 1604, 1606, 1608, 1610, 1613, 1614, 1616, 1620, 1621, 1622, 1624, 1622, 1623, 1624, 1625, 1627, 1628, 1628]
```

2026-11-25 1,598 → 2026-12-24 1,628（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-21 · 置信度 high · 依据 README sha `9ab48131320d` · [字段定义](../../DATASET.md)*
