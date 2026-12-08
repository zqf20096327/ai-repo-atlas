# hwfengcs/VeriGraph

⭐ 50 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/hwfengcs/VeriGraph) · 个人维护 · 中文 README

**可审计的多智能体研究 agent：引用核验+人工审批+可重放**

基于 LangGraph 的多智能体深度研究工具，将研究流程建模为可审计状态机：计划阶段在 interrupt_before 审批门暂停并由 SQLite 检查点持久化，生成后用 validate_citations() 剥离不存在的 [E#] 引用 ID，每次运行输出可重放的 Trace v2 包。提供 6 场景离线确定性基准与 --live 真实模型评测（LLM-as-judge）。支持 deepseek/openai/claude/gemini 四种 provider，零 key 快速体验，CLI 为 verigraph/sdyj，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层引用完整性机制：证据选择、prompt 内联 [E#] 引用、生成后校验剥离
- HITL 审批门 + SQLite 检查点支持崩溃后 resume 续跑
- Trace v2 与 prompt-hash 匹配的可确定性重放
- 离线确定性 CI 基准门 + --live LLM-as-judge 消融评测

## 适用场景

- 需要每条结论可追溯证据来源的研究报告生成
- 研究 agent 运行中断/崩溃后从检查点恢复
- 在 CI 中对 agent 护栏指标做回归门禁

## 场景标签

`多智能体` `模型评测` `RAG` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Evidence-grounded LangGraph multi-agent research with human-in-the-loop checkpoints, deterministic Trace v2 repla
> L12: > Most open-source "deep research" demos chain opaque LLM loops that burn tokens, invent citations, and break silen
> L71: - **3-Layer Citation Integrity** (SDYJ_Agents/utils/evidence.py): Relevance- and character-budgeted evidence select

## 星数曲线

```mermaid
xychart-beta
    title "hwfengcs/VeriGraph 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-08"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-12-06 50 → 2026-12-08 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `deaf2f41b690` · [字段定义](../../DATASET.md)*
