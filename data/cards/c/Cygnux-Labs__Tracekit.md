# Cygnux-Labs/Tracekit

⭐ 1,023 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Cygnux-Labs/Tracekit) · [官网](https://cygnuxlabs.com/tracekit) · 组织维护

**给 AI agent 工具调用做防篡改审计与策略拦截的安全库**

Tracekit 嵌入 agent 的工具调用路径：每次调用先判定（允许/拒绝/转人工审批，审批绑定精确参数且一次性），随后由 agent 不可触及的签名进程把调用、决策与结果写入哈希链追加式日志，借鉴 Certificate Transparency 由独立见证者共同签名。每次运行可导出 .tkb 文件，任何人在浏览器或 Python/TypeScript/Go 验证器中离线校验，篡改会定位到具体事件。支持 40+ agent 框架接入，MIT 许可，自托管运行。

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

- 运行前逐调用策略门控：allow/deny/转人工，审批绑定精确参数
- 签名进程持有哈希链日志，agent 无法改写，丢失事件生成已签名空隙
- .tkb 文件离线可验证，浏览器即可核验，篡改定位到事件编号
- 三行代码接入：pip 安装 + tracekit.instrument() 自动发现框架

## 适用场景

- 编码 agent 上线后审计它到底改了什么、跑过哪些命令
- 把 agent 接入生产数据库/邮件/支付前拦截危险调用
- 给企业客户的每个 agent 运行交付可自行核验的证据文件
- 按 EU AI Act、ISO 42001 等映射准备审计材料

## 场景标签

`LLM 可观测性` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L130: `tracekit.instrument()` starts a dev signer (or reuses the running one) and gates and records every tool and model
> L135:  Works with Claude Code, Codex CLI, Cursor and Gemini CLI; the Python and TypeScript SDKs; the OpenAI Agents SDK, 

## 星数曲线

```mermaid
xychart-beta
    title "Cygnux-Labs/Tracekit 星数(近 24 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 63 --> 1110
    line [358, 359, 150, 603, 605, 646, 687, 726, 727, 728, 772, 734, 760, 799, 841, 837, 914, 917, 921, 932, 977, 983, 1020, 1023]
```

2026-11-01 358 → 2026-12-04 1,023（+665）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `01fb903fc0b0` · [字段定义](../../DATASET.md)*
