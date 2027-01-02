# Antoine-Thomas/UH-Universal-Harness

⭐ 23 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Antoine-Thomas/UH-Universal-Harness) · 个人维护

**本地优先的桌面 agent harness：带工具循环、记忆与驾驶舱界面**

UH 是本地运行的 agent harness，包含 agent 循环（run_turn 执行模型请求的工具并按 max_iterations 预算停止）、工具集（文件读写、终端、搜索、记忆、MCP）、SQLite 会话存储与全文检索、本地 Web 驾驶舱界面。可选后端 UHB 提供多提供商模型路由、审批网关（单次 nonce 与文件状态校验）与 RAG 二脑。运行仅需 Python ≥3.10 和 httpx，无账户与首启 API key。权限模型区分只读/写入/执行模式，遥测与切换均打印可见。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- run_turn agent 循环：执行工具、回填结果、硬性迭代预算
- Ollama 优先的多级 fallback 路由，每次切换打印原因
- UHB 审批网关：单次 nonce 绑定文件 SHA-256 状态，变更即拒绝
- MCP 客户端支持 stdio 外部服务器与每服务器白名单

## 适用场景

- 本地运行一个可调用工具的桌面 AI 助手
- 通过 MCP 接入外部工具服务器并控制权限
- 离线管理会话历史与记忆图谱
- 多提供商模型路由与成本可控的工具调用

## 场景标签

`AI 助手` `模型网关` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L8: A local-first agent harness for your desktop: a conversation with tools, a cockpit in its own
> L24: UH runs on its own; UHB is optional and adds routing across providers, a single place where

## 星数曲线

```mermaid
xychart-beta
    title "Antoine-Thomas/UH-Universal-Harness 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-15", "2027-01-02"]
    y-axis "stars" 20 --> 24
    line [21, 23, 23]
```

2026-12-04 21 → 2027-01-02 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `40add8664abc` · [字段定义](../../DATASET.md)*
