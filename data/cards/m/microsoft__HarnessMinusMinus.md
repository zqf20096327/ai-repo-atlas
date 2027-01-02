# microsoft/HarnessMinusMinus

⭐ 307 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/microsoft/HarnessMinusMinus) · 组织维护 · 中文 README

**优化 agent 执行图以降低 token 消耗的研究框架**

微软亚洲研究院与清华的论文官方实现：将 agent harness 建模为可执行决策图（EDG），通过递归自我改进（RSI）增删改节点与边，配合 Guarded Decision Reuse 与 Certified Callback Substitution 两种图编辑算子，在不改变底层模型权重的前提下降低端到端 token 用量并保持任务成功率。支持从简单 harness 起步或改进 Codex、DeepSeek Harness 等现有 harness，在 HumanEval、MBPP、GAIA2、MiniWoB++ 等基准上给出实验结果；Python 核心包无第三方运行时依赖，Node.js 22+ 亦为必需。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 harness 建模为可执行决策图（EDG），RSI 通过增删改节点/边优化
- 两种专用图编辑算子：GDR 守卫决策复用与 CCS 认证回调替换
- 可改进现有 harness（Codex、DeepSeek Harness），模型权重保持固定
- 提供 pi 扩展与复现脚本，示例无需 provider 凭据

## 适用场景

- 为现有 agent harness 降低端到端 token 成本
- 在保持成功率的约束下优化 agent 执行流程
- 复现论文中 HumanEval/MBPP/GAIA2 等 token 效率实验

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15: HarnessMinusMinus (HarnessMM) uses recursive self-improvement (RSI) to **reduce the tokens**
> L23: HarnessMM models the agent harness as an **Executable Decision Graph (EDG)**:
> L53: HarnessMM turns the harness into an editable execution graph and uses task feedback to find changes that save token

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/HarnessMinusMinus 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 335
    line [18, 25, 40, 47, 58, 72, 83, 101, 113, 121, 132, 140, 143, 149, 159, 169, 184, 197, 204, 219, 230, 245, 257, 265, 299, 307, 307]
```

2026-12-03 18 → 2027-01-02 307（+289）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `295062cc373b` · [字段定义](../../DATASET.md)*
