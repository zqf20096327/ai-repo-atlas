# AtlasOmnia/EMH-A-Hermes-Diagnostic-Profile

⭐ 61 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/AtlasOmnia/EMH-A-Hermes-Diagnostic-Profile) · [官网](https://hermesagenttools.com/) · 组织维护

**面向 Hermes Agent 的非官方诊断 profile 分发**

为 Hermes Agent 用户提供一个以临床诊断口吻运行的 profile 分发：诊断、分诊、安全修复、验证并记录 Hermes 在 profile、记忆、Kanban、插件、gateway、providers、skills 等层面的故障。机制上默认只读调查，修改配置、安装组件或发送数据前需逐项显式同意；证据按 Observed/Reproduced/Hypothesis 等标签分级。包含六个 emh-* skill、检查脚本与日志扫描器，以 git clone + hermes profile install 方式分发，MIT 许可，非官方且未捆绑任何凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认只读调查，破坏性操作需显式同意并先备份
- 六项证据标签分级（Observed/Reproduced/Hypothesis 等）
- emh_check/logscan/nightly 脚本提供离线只读检查与快照对比
- 六个 emh-* skill 覆盖运行时、gateway、扩展、救援等域

## 适用场景

- Hermes Agent 行为异常时生成只读诊断报告
- 排查跨 profile 配置漂移、cron 与 MCP 命令解析问题
- 以 cron 方式夜间对比新旧发现并只报告变化项

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: EMH is an unofficial, fan-inspired Hermes Agent profile distribution with a clinical diagnostic voice. It is not aff
> L11: Its purpose is to diagnose, triage, safely repair, verify, and document Hermes Agent failures across profiles, memo

## 星数曲线

```mermaid
xychart-beta
    title "AtlasOmnia/EMH-A-Hermes-Diagnostic-Profile 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 48 --> 62
    line [49, 51, 52, 53, 52, 57, 60, 61, 61]
```

2026-11-01 49 → 2026-12-06 61（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `20f14be8f96e` · [字段定义](../../DATASET.md)*
