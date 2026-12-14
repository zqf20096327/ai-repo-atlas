# Ashveil1/Elengenix

⭐ 14 · Python · GPL-3.0 · 推送 2026-11-08 · [GitHub](https://github.com/Ashveil1/Elengenix) · 个人维护

**面向安全研究的自主 AI Agent：自动化漏洞侦察与检测**

基于 Python 的安全研究 Agent（VulnAgent）：接收目标后由 LLM 推理决策工具调用顺序，内置 25 个工具（端口扫描到 fuzzing），可运行时创建/修改自身工具；另配一条不依赖 LLM 的确定性 Web 漏洞基线检测（SQL 注入、XSS、IDOR、SSRF、XXE 等 17+ 类，含利用证明）。每次命令经治理层按 SAFE/PRIVILEGED/DESTRUCTIVE 分级管控，支持跨会话记忆（ChromaDB）、MCP 后台自动启动，报告输出 Markdown/HTML/PDF 并附 CVSS v3.1 评分。仅限扫描自有或获授权目标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 自主决策工具选择与执行流程，可运行时创建/修改 Python 工具
- LLM 无关的确定性 Web 漏洞基线检测（SQLi/XSS/IDOR/SSRF/XXE 等，含利用证明）
- Governance 层按风险分级管控命令，PRIVILEGED 需用户批准，strict 模式直接阻断
- 跨会话 Memory/Skills 持久存储（memory.json / skills.json）与 MCP 后台集成

## 适用场景

- 对自己拥有授权的目标执行自动化漏洞挖掘
- 用内置离线 benchmark（10 个植入漏洞）跑 precision/recall/F1
- 通过 Telegram 接收侦察与分析的实时告警
- 生成带 CVSS v3.1 评分的 Markdown/HTML/PDF 漏洞报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L17: Elengenix is a **true autonomous AI agent** for security research. It doesn't follow checklists or script chains — 
> L96: Elengenix uses **VulnAgent** — a genuine autonomous AI agent with **free will** over tool selection and execution f
> L239: Supported: OpenAI, Anthropic, Google Gemini, Groq, DeepSeek, Ollama (local), and more.

## 星数曲线

```mermaid
xychart-beta
    title "Ashveil1/Elengenix 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-14"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-04 13 → 2026-12-14 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `db8b1e9a3684` · [字段定义](../../DATASET.md)*
