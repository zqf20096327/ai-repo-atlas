# microsoft/SkillLens

⭐ 273 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/microsoft/SkillLens) · [官网](https://microsoft.github.io/SkillLens/) · 组织维护

**研究模型生成 agent 技能全生命周期的实验框架**

微软研究院 AgentOpt 系列中的研究框架，围绕「经验生成→技能抽取→技能消费」三阶段组织实验，分为四个阶段 CLI 子命令（infer/convert/extract/infer --skill-set）。提供五个 agent 基准（SWE-bench、ALFWorld、SpreadsheetBench、BFCL v4、SEAL-0）的统一轨迹加载，支持 sequential 与 parallel 两种抽取方法，并输出 Extraction Efficacy 与 Target Evolvability 的可复现评测流水线。配置通过 YAML 描述 LLM provider 与模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个 agent 基准的统一轨迹加载
- sequential 与 parallel 两种技能抽取方法
- skilllens infer CLI 支持带/不带技能注入的统一推理
- Extraction Efficacy 与 Target Evolvability 可复现评测

## 适用场景

- 研究技能注入对目标模型在基准任务上的效用
- 从 agent 轨迹中批量抽取可复用技能集
- 对比不同抽取方法对评测指标的影响

## 场景标签

`模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: **Skill***Lens* is a framework for systematically studying *model-generated agent skills* across their full lifecyc
> L22: - 🚀 **Unified inference CLI** (`skilllens infer`) that runs any benchmark with or without skill injection
> L76: SkillLens is part of the **AgentOpt** series from Microsoft Research. Each project tackles one part of an agent sys

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/SkillLens 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 177 --> 281
    line [185, 186, 187, 188, 189, 190, 194, 197, 199, 207, 216, 236, 242, 247, 248, 249, 253, 256, 261, 263, 266, 268, 271, 273, 273]
```

2026-11-25 185 → 2026-12-24 273（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `38e0b8d7698d` · [字段定义](../../DATASET.md)*
