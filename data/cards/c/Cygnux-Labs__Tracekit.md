# Cygnux-Labs/Tracekit

⭐ 932 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Cygnux-Labs/Tracekit) · [官网](https://cygnuxlabs.com/tracekit) · 组织维护

**为 AI agent 的工具调用做事前策略管控与防篡改可验证审计记录**

Tracekit 嵌入 agent 的工具调用路径：每次调用执行前按策略判定放行、拒绝或交由人工审批，审批精确绑定参数且一次性生效。调用、决策与结果由 agent 无法触及的独立 signer 进程签名写入哈希链追加日志，单次运行导出为 .tkb 文件，任何人在浏览器或离线环境即可校验，被篡改的记录会被定位到具体事件。提供 Python/TypeScript/Go 验证器、42 个 agent 框架接入、MCP/shell/SQL/HTTP 等策略包，并给出与 EU AI Act、ISO/IEC 42001、NIST AI RMF、OWASP 的映射。MIT 许可，Python 3.9–3.13，框架集成需 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具调用执行前策略判定：allow/deny/人工审批，审批绑定精确参数
- 独立 signer 进程签名的哈希链日志，.tkb 文件支持离线与浏览器验证
- 42 个 agent 框架/编码 agent 接入，含 Claude Code hooks 与 MCP 策略包
- Python/TypeScript/Go 三种验证器，开放文件格式，MIT 许可

## 适用场景

- agent 上生产前拦截危险调用（删除数据、读取凭证、force-push）
- 向企业客户出示每次 agent 运行的可独立验证记录
- 安全团队建立统一管控点、职责分离与事件审查证据
- 审计/GRC 人员自行核验 AI agent 行为记录并映射合规框架

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **Tracekit checks each tool call your agent makes before it runs, and risky calls wait for a person to approve them.
> L130: `tracekit.instrument()` starts a dev signer (or reuses the running one) and gates and records every tool and model
> L135:  Works with Claude Code, Codex CLI, Cursor and Gemini CLI; the Python and TypeScript SDKs; the OpenAI Agents SDK, 

## 星数曲线

```mermaid
xychart-beta
    title "Cygnux-Labs/Tracekit 星数(近 25 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 72 --> 1010
    line [250, 259, 353, 355, 357, 358, 359, 150, 603, 605, 646, 687, 726, 727, 728, 772, 734, 760, 799, 841, 837, 914, 917, 921, 932]
```

2026-10-27 250 → 2026-11-29 932（+682）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `9c267c219c76` · [字段定义](../../DATASET.md)*
