# mfzeidan/localcpa

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/mfzeidan/localcpa) · [官网](https://github.com/mfzeidan/localcpa/releases/latest) · 个人维护

**全本地零依赖的记账与 CPA 会计 MCP 服务器**

在 127.0.0.1 本地运行的簿记/会计工作台，以 MCP 服务器形式提供 45 核心 + 25 SMB 共 70 个确定性工具（整数分精确计算）：银行 CSV/PDF 对账至 $0.00、Schedule C/1120-S/1065/1099-NEC 税表映射、Excel 审计、US GAAP/GASB/Single Audit 工具集。面向 CPA、EA、记账员、审计师与小企业主。核心工具链不依赖 LLM；可选在本地接入 Ollama/llama.cpp 做收款方分类与凭证 OCR，且从不自动入账。零第三方 Python 依赖，按客户隔离 SQLite 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 70 个确定性整数分工具，Tier 0 模式无需 LLM 与 GPU
- IRC § 7216 合规架构：数据不离开本机、按客户隔离 SQLite
- 支持 Streamable HTTP 与 stdio MCP，接入 Grok Bot/Claude Code/Cursor 等
- 银行 CSV/PDF $0.00 对账与哈希链式账本、期末锁定与签字流程

## 适用场景

- 为小企业客户做补账与月度 write-up 并出具 $0.00 对平的底稿包
- 通过 Claude Code/Cursor 等 agent 以零界面模式自动导入流水并处理异常
- 处理客户报税信息时避免数据发送到云端 LLM 以满足 IRC § 7216
- 生成 Schedule C/1120-S/1065 税行底稿与 1099-NEC/W-9 追索清单

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L23: 1. **Zero Cloud Disclosure (`IRC § 7216`-Safe by Architecture):** Under `Treas. Reg. § 301.7216-1(b)(5)`, sending i
> L49: ### Zero-Screen Agent Mode (Grok Bot, Claude Code & MCP)

## 星数曲线

```mermaid
xychart-beta
    title "mfzeidan/localcpa 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `cce79dd34eec` · [字段定义](../../DATASET.md)*
