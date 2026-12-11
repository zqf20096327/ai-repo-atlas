# Cygnux-Labs/Tracekit

⭐ 1,016 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Cygnux-Labs/Tracekit) · [官网](https://cygnuxlabs.com/tracekit) · 组织维护

**给 AI agent 工具调用做防篡改审计与策略拦截的记录器**

Tracekit 以工具调用路径中的旁路进程工作：每次工具调用前按策略允许、拒绝或转人工审批，调用、决策与结果由 agent 触不到的签名进程写入哈希链式只追加日志，每次运行导出为一个 .tkb 文件供任何人离线（含浏览器）验证，篡改会定位到具体事件记录。机制参照 Certificate Transparency，由独立 witness 联签；内置 shell、文件、SQL、HTTP、邮件、支付等策略包，映射 EU AI Act、ISO/IEC 42001 等合规框架。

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

- 每次工具调用运行前拦截：允许、拒绝或绑定精确参数的人工审批
- 签名进程与 agent 隔离，丢失事件以签名缺口形式呈现
- .tkb 文件支持离线验证，输出 VERIFIED 或定位篡改事件
- 支持 43 种 agent 与框架接入，Python/TypeScript/Go 验证器

## 适用场景

- 开发者在自动运行编码 agent 后核对其改动过哪些文件与命令
- 将 agent 上线到数据库、邮件、支付等真实系统前拦截危险调用
- 向企业客户交付可由客户自行离线核验的 agent 行为凭证
- 审计/安全团队建立统一控制点与事故复盘证据链

## 场景标签

`LLM 可观测性` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L36: Tracekit sits in the tool-call path, the way a flight recorder sits in a plane:
> L150: `tracekit.instrument()` starts a dev signer (or reuses the running one) and gates and records every tool and model
> L155:  Works with Claude Code, Codex CLI, Cursor and Gemini CLI; the Python and TypeScript SDKs; the OpenAI Agents SDK, 

## 星数曲线

```mermaid
xychart-beta
    title "Cygnux-Labs/Tracekit 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 654 --> 1056
    line [687, 726, 727, 728, 772, 734, 760, 799, 841, 837, 914, 917, 921, 932, 977, 983, 1020, 1023, 1022, 1019, 1018, 1014, 1016, 1016]
```

2026-11-12 687 → 2026-12-11 1,016（+329）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `b6ed2b975c9f` · [字段定义](../../DATASET.md)*
