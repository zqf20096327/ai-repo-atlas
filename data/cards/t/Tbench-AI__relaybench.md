# Tbench-AI/relaybench

⭐ 7 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Tbench-AI/relaybench) · [官网](https://relay.tbench.in) · 组织维护

**面向开发者的多智能体编码交接基准与 HANDOFF.md 质检 CLI**

纯 Python 3.11+ 标准库实现的零运行时依赖 CLI 与 GitHub Action，包含两部分：一是 HANDOFF.md 交接文档的生成、lint 与 0–100 打分（检查字节预算、文件路径真实性、矛盾、转录走私与提示注入）；二是确定性多阶段编码交接基准，内置 3 个 public_reference 套件、9 相位验证、计算预算路由器与 MAGRPO rollout 导出，另提供任务脚手架向导与提交包校验。维护方另托管 relay.tbench.in 私有留出评测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HANDOFF.md lint/score：字节预算、文件路径接地、矛盾与注入检测
- 3 个内置 public_reference 多阶段套件与 9 相位确定性验证
- 严格约束计算预算的分阶段模型路由（--budget-usd）
- MAGRPO JSONL rollout 导出与提交包 SHA-256 校验

## 适用场景

- 分支交接前检测 HANDOFF.md 中的幽灵文件引用
- 在 PR 中以 GitHub Action 作为交接文档质量门禁
- 按预算生成多阶段模型路由方案并导出 rollout 数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: **Tbench RelayBench** gives you two things out of the box with **zero runtime dependencies** (pure Python 3.11+ std
> L13: 1. **A daily developer CLI & GitHub Action for `HANDOFF.md`** - generate, lint, and score repository handoff notes 
> L14: 2. **A deterministic multi-stage coding handoff benchmark, budget router, and MAGRPO exporter** - ship with 3 verif

## 星数曲线

```mermaid
xychart-beta
    title "Tbench-AI/relaybench 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 7, 7]
```

2026-12-24 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `649c379ccb67` · [字段定义](../../DATASET.md)*
