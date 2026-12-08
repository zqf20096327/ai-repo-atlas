# FailproofAI/failproofai

⭐ 10,537 · TypeScript · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/FailproofAI/failproofai) · [官网](https://befailproof.ai) · 组织维护 · 中文 README

**为 AI agent 运行时提供追踪、审计与策略执行的观测平台**

以 CLI + Rust 后台守护进程 + Failproof Cloud 的组合形式运行：接入 12 种 agent harness（Claude Code、Codex、Cursor、Hermes、OpenClaw 等），将各 harness 的事件（会话开始、工具调用、停止等）映射为 29 种统一事件，写入追踪；Cloud 端按计划读取会话并聚类为命名的失败模式与洞察，可一键生成策略。策略支持 JavaScript 代码与自然语言判定模型两种形式，返回 allow/deny/instruct 决定，可在工具执行前阻止或中途引导 agent。npm 全局安装，云服务含免费计划，企业版支持自托管。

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

- 将 12 种 harness 的方言统一为 29 种规范事件与一种策略 API
- Rust 守护进程实现每策略检查 ~0.7ms p50，随系统服务常驻
- 审计将历史运行聚类为失败模式并自动起草策略
- 策略返回 allow/deny/instruct 三种决定，instruct 可中途引导 agent

## 适用场景

- 收集本机上多个 coding CLI agent 的历史运行并分析失败模式
- 在生产环境阻止 agent 读取 .env、误删目录或越权改基础设施
- 为业务 agent（如退款审批）设置额度与权限策略
- 将新会话按历史失败模式做 eval 评分并告警到 Slack/邮件

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L20: **Failproof lives in your agent's runtime and hears every hook event it fires**: the
> L30: **12 agent harnesses**, one policy API: Claude Code, Codex, Cursor, Hermes, OpenClaw and more
> L42: Building your own agent, on any framework or none? Report its runs through the

## 星数曲线

```mermaid
xychart-beta
    title "FailproofAI/failproofai 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 8012 --> 10764
    line [8241, 8374, 8614, 8760, 8841, 8957, 9076, 9342, 9631, 9792, 9849, 9891, 10019, 10108, 10136, 10182, 10264, 10274, 10385, 10442, 10481, 10492, 10501, 10526, 10529, 10535, 10535]
```

2026-11-08 8,241 → 2026-12-08 10,535（+2,294）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `dccb92434ebb` · [字段定义](../../DATASET.md)*
