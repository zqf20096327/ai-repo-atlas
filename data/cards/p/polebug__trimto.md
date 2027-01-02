# polebug/trimto

⭐ 40 · TypeScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/polebug/trimto) · [官网](https://trimto.polebug.com) · 组织维护 · 中文 README

**面向 AI 开发者的 LLM 成本审计与节省验证 CLI 工具**

TrimTo 是一个 Node.js CLI，扫描代码库中的 LLM 调用点与日志，用 84 条内置规则审计提示缓存、工具/MCP 载荷、重试循环、RAG 与模型选择等六类浪费，生成映射到代码行的 PDF 报告；通过本地离线回放多天历史日志验证缓存与 TTL 节省，并用 trimto bench 在真实业务对话上做质量基准，失败会阻断变更。支持 CI 成本检查与部署前后账单对比，运行 100% 本地、无遥测。依赖 Node.js 22.18+ 与一个本地编码 agent CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 84 条内置审计规则覆盖缓存、载荷、重试、RAG、模型选择等六类浪费
- 离线回放多天日志验证缓存/TTL 节省，无需真实 LLM 调用
- 质量基准（trimto bench）用 must-pass 工作流自动阻断质量回归
- GitHub Actions CI 成本检查（约 2 秒，无 LLM 调用）

## 适用场景

- 审计 AI agent 项目里不断增长的 LLM 账单并定位到具体代码行
- 上线前用真实日志回放验证缓存修复的实际节省金额
- 在 CI 中拦截成本回退或误用更贵模型的 PR
- 本地敏感代码库中离线完成成本审计（不出 prompt 数据）

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Audit LLM spend across code and logs, generate an actionable report, verify fixes with real-log replay, and ship on
> L32: As AI agents add more tools and longer contexts, LLM bills grow quickly. TrimTo turns cost reduction into a clear, 
> L53: 1. Connects to your local agent CLI and wires TrimTo's read-only tools automatically, with no manual config editing

## 星数曲线

```mermaid
xychart-beta
    title "polebug/trimto 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 33 --> 40
    line [34, 38, 39, 39]
```

2026-12-30 34 → 2027-01-02 39（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c481dfcbc8b0` · [字段定义](../../DATASET.md)*
