# SimulaMet/SimpleAudit

⭐ 35 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/SimulaMet/SimpleAudit) · 组织维护

**本地优先的 AI 系统红队审计框架：对抗性探测与安全评测**

由 Simula/SimulaMet 与挪威卫生局合作开发的轻量级 AI 安全审计与红队框架，通过对抗性探测对 AI 系统做多语言审计。支持本地运行的开源模型（无需 API），也可选调用 API 模型，并可用 LLM 作为评审（judge）。提供实验机制：多模型跑同一场景包、多次重复运行测稳定性（熵、序数分布、fragile 标记）、自适应重跑、评审鲁棒性检查（换 judge、改写 prompt、转录扰动、重判）。PyPI 安装，另有 SimpleAudit Studio Web 界面。默认不收集或传输用户数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先审计开源模型，无需 API 即可运行
- 稳定性分析：重复运行、熵与 fragile 场景标记、自适应重跑
- 评审鲁棒性检查：跨 judge、prompt 变体、5 种转录扰动、rejudge
- SimpleAudit Studio 提供 Web 界面与在线 demo

## 适用场景

- 上线前对 LLM 系统做安全红队审计
- 跨多个模型运行同一场景包并比较结果
- 检验 LLM 评审打分在措辞扰动下的稳定性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: SimpleAudit is a simple, extensible, local-first framework for multilingual auditing and red-teaming of AI systems 
> L66: Run the same scenario pack across multiple models and compare results.
> L77: LLM judge verdicts are non-deterministic. Use `n_repetitions` to run each audit multiple times and measure how stab

## 星数曲线

```mermaid
xychart-beta
    title "SimulaMet/SimpleAudit 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-21"]
    y-axis "stars" 31 --> 36
    line [32, 33, 34, 35, 35]
```

2026-11-22 32 → 2026-12-21 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bc6436e12e13` · [字段定义](../../DATASET.md)*
