# InternLM/Sage-Evolve

⭐ 44 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/InternLM/Sage-Evolve) · [官网](https://sage-evolve.github.io/) · 组织维护 · 中文 README

**给模型训练者的自动化后训练自进化框架：诊断→建数据→训练→评测闭环**

将后训练编排为自动化研究循环的框架：给定目标能力后，agent 执行诊断、规划、数据构建、训练、评测的七阶段流水线，引擎只依赖 Python 标准库，通过 state.json 持久化进度并支持恢复与专家中断。核心机制是双环协同：固定基准提供稳定基线，动态能力矩阵持续暴露新短板；测试集与训练隔离，agent 仅见黑盒评测反馈。需 Python 3.11+ 与至少一个支持的 Agent CLI，训练依赖外部框架（XTuner/verl/slime/miles/AReaL）。已在 35B 规模、13 个文本基准上做过测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双环机制：固定基准基线 + 动态能力矩阵，黑盒评测反馈驱动
- 4 种 Agent CLI 适配（Claude Code、Codex、OpenCode、DeepSeek Harness）
- 5 个开源训练框架统一封装于 oss-sft-runner 技能
- 实验树与技能持久化：假设、结果与修复策略跨轮次复用

## 适用场景

- 对开源模型做持续的后训练能力补强
- 自动化多轮实验管理并沉淀可复用训练策略
- 隔离测试集条件下通过黑盒评测信号迭代模型

## 场景标签

`模型训练` `模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L5:  An automated post-training loop where agents run <code>diagnosis → planning → data construction → training → evalua
> L45: |Backends|`oss-sft-runner`, `oss-eval-runner`|Wrappers for 5 training frameworks (`xtuner`, `verl`, `slime`, `miles

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/Sage-Evolve 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 7 --> 47
    line [10, 19, 24, 29, 31, 33, 35, 42, 44]
```

2026-12-04 10 → 2026-12-19 44（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `dd10a590d9ff` · [字段定义](../../DATASET.md)*
