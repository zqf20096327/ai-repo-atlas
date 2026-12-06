# facebookresearch/swe-sweep

⭐ 269 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/facebookresearch/swe-sweep) · [官网](https://swesweep.com) · 组织维护

**评测 LM 在真实仓库中发现并修复 bug 数量的基准**

由 Meta 开源的研究者向基准框架：给定真实代码仓库，agent 在无任何 bug 类型或位置提示的条件下，自主发现并修复尽可能多的 bug。本仓库是 harbor 框架之上的薄封装，提供任务定义、补丁应用 agent 与独立 verifier 环境评测流程，最终得分按各任务 bug 数加权为微平均。支持 uv/pip 安装，含测试与 lint 钩子，评测结果写入 jobs/ 目录，提供 sweep eval/info 等 CLI 命令与论文引用。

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

- agent 在真实仓库中无提示地发现并修复多个 bug
- 独立的 verifier 环境对提交补丁做评测
- 最终分数为按任务 bug 数加权的微平均
- 提供 sweep infra doctor 环境自检与 CLI 汇总工具

## 适用场景

- 评测 agent 在大型代码库中的自主查修 bug 能力
- 对比不同模型或 agent 提交的补丁质量
- 为 LLM 软件工程能力研究提供可复现基准

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Given a real repository, an agent must discover & repair as many bugs as they can.
> L16: > The code in this repo is only a thin wrapper around harbor, however see the warning below regarding harbor versio
> L79: The command runs the corresponding Harbor task with a small patch-applying agent. Harbor

## 星数曲线

```mermaid
xychart-beta
    title "facebookresearch/swe-sweep 星数(近 21 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 183 --> 276
    line [190, 225, 227, 229, 230, 233, 239, 241, 243, 246, 247, 249, 250, 251, 259, 263, 265, 266, 267, 269, 269]
```

2026-11-06 190 → 2026-12-06 269（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `86a575e37a27` · [字段定义](../../DATASET.md)*
