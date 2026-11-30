# jnamaya/SAFi

⭐ 69 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/jnamaya/SAFi) · [官网](https://selfalignmentframework.com/) · 个人维护

**给 AI Agent 提供策略执行与审计的治理网关**

SAFi 是面向 AI Agent 的开源治理网关，采用客户端-服务器架构：终端内以瘦客户端方式运行沙箱化 Agent，服务器集中持有账号、分组与策略并对每次工具调用做实时策略门控与风险分级，决策记录进哈希链式审计日志。内置软件工程、安全、系统管理三个 Agent，支持通过 Web 面板自建 Agent 和通过 /evaluate 网关纳管外部 Agent。可通过安装脚本装 CLI，服务器用 Docker 自托管（需 Python 3 与 Docker），另有付费硬件一体机形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对每次 Agent 工具调用做实时策略门控与哈希链审计日志
- 内置 Coding/Security/Sysadmin 三个绑定策略的 Agent，支持 Linux bubblewrap 沙箱
- 确定性敏感数据拦截（Luhn、IBAN、ABA、SSN 校验），默认关闭可按需启用
- 提供 /evaluate 外部 Agent 网关与四角色权限体系（admin/editor/auditor/member）

## 适用场景

- 企业部署 AI Agent 时按自有策略限制其可执行操作
- 为合规审计留存 Agent 每次决策的防篡改证据链
- 在处理敏感数据的流程中拦截卡号/SSN 等标识符外发
- 对已有 Agent 系统统一接入策略审计而不重构编排

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L8: > SAFi is an open source governance gateway for AI agents. It lets you enforce your policies in real time, govern to
> L26:  • Zero LLM API keys on laptop         • Deterministic policy & risk gates (R0–R4) + audit scoring
> L93: - **External Agent Gateway (`/evaluate`):** Already have an agent stack? Route its drafts through SAFi's `/evaluate

## 星数曲线

```mermaid
xychart-beta
    title "jnamaya/SAFi 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-11-06", "2026-11-08", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 61 --> 70
    line [63, 62, 63, 62, 65, 67, 69]
```

2026-10-28 63 → 2026-11-30 69（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `cbae40e9a852` · [字段定义](../../DATASET.md)*
