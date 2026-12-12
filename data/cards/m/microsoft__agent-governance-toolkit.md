# microsoft/agent-governance-toolkit

⭐ 6,655 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/microsoft/agent-governance-toolkit) · 组织维护 · 中文 README

**给 AI Agent 加策略管控、身份与审计的治理工具包**

微软发布的面向自治 AI Agent 的治理工具包，覆盖策略执行、零信任身份、执行沙箱与 SRE 可靠性，宣称覆盖 OWASP Agentic Top 10。核心机制是在工具调用到达执行层前由确定性策略引擎拦截：govern() 包装器对每次调用评估 YAML 策略、写审计日志并在违规时抛出 GovernanceDenied。以 Python 为主（v4.1.0 起将 45 个包合并为 5 个分发），另提供 TypeScript/.NET/Rust/Go SDK 与 agt CLI（安装检查、OWASP 验证、策略 lint、提示注入审计）。各层可选，多数场景仅需策略执行加审计。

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

- govern() 两行代码包装任意工具函数并强制策略
- 策略引擎 + 身份（SPIFFE/DID/mTLS）+ 防篡改审计日志分层架构
- 五个语言 SDK 与 agt CLI（OWASP 合规验证、红队扫描）
- 支持 14+ Agent 框架集成（原生/适配器/插件）

## 适用场景

- 给多 Agent 系统的每个工具调用加策略门控与审计
- 满足审计方对 Agent 决策可追溯记录的要求
- 上线前对提示注入做自动化审计与 CI 门禁
- 在多语言技术栈中统一接入 Agent 治理

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: Policy enforcement, identity, sandboxing, and SRE for autonomous AI agents. One `pip install`, any framework.
> L178: Every layer is optional. Start with `govern()` and add layers as your risk profile grows. Most teams run policy en
> L247: |Framework|Integration|

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/agent-governance-toolkit 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 6553 --> 6675
    line [6563, 6564, 6566, 6575, 6576, 6578, 6581, 6585, 6589, 6594, 6598, 6609, 6615, 6618, 6617, 6624, 6630, 6636, 6639, 6644, 6649, 6652, 6662, 6665]
```

2026-11-13 6,563 → 2026-12-12 6,665（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `66df494f9cf7` · [字段定义](../../DATASET.md)*
