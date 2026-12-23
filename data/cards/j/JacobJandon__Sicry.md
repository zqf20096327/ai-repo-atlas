# JacobJandon/Sicry

⭐ 22 · Python · NOASSERTION · 推送 2026-11-12 · [GitHub](https://github.com/JacobJandon/Sicry) · [官网](https://github.com/JacobJandon/Sicry) · 个人维护

**给 AI 代理提供 Tor/.onion 网络访问层的单文件工具库**

单 Python 文件实现的 Tor/.onion 访问层，面向 AI 代理集成：暴露 6 个工具（Tor 健康检查、线路轮换、网页抓取、17 个暗网搜索引擎并发检索、LLM OSINT 报告、引擎状态检查）及 3 个辅助函数。支持 Anthropic/OpenAI/Gemini 三种工具 schema 格式，提供 LangChain、CrewAI、MCP 等框架集成示例与 CLI。部分 LLM 功能需 API key，无 key 时搜索/抓取功能仍可用；需本地运行 Tor 守护进程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件接入：6 个工具 + 3 个 LLM 辅助函数，经 Tor 访问明网与 .onion 隐藏服务
- 同时检索 17 个暗网搜索引擎并按 URL 去重
- 4 种 OSINT 分析模式（threat_intel/ransomware/personal_identity/corporate）生成结构化报告
- 支持 MCP server，可注册到 Claude Desktop/Cursor/Zed

## 适用场景

- 让代理通过 Tor 检索与抓取 .onion 隐藏服务内容
- 安全研究中的暗网威胁情报收集与结构化报告生成
- 将暗网搜索工具以 MCP 方式接入桌面代理客户端

## 场景标签

`网页抓取` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L1: # SICRY™ — Tor/Onion Network Access Layer for AI Agents
> L8: One Python file. Drop it into any project and your AI agent gets full access to the Tor/.onion dark web — the same c
> L23: SICRY™ gives AI agents exactly 6 tools — the same 6 they already know how to use for the clearnet, just now running

## 星数曲线

```mermaid
xychart-beta
    title "JacobJandon/Sicry 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-02", "2026-12-23"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-24 20 → 2026-12-23 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `31d60a0b9d6d` · [字段定义](../../DATASET.md)*
