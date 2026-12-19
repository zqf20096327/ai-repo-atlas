# DeepGym/deepgym

⭐ 82 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/DeepGym/deepgym) · [官网](https://deepgym.io) · 组织维护

**为团队构建可验证奖励的 RL 环境并训练评估模型**

DeepGym 是 Python 库与命令行工具，供构建强化学习环境（gym：任务、0-1 评分 grader、参考解答），训练前用 QA gate 校验 grader（参考解答须得分、空答案/作弊答案/破损版本须零分），在本地容器或云端沙箱隔离运行模型与 agent，逐步记录含 token 用量、成本与判定的 trace，并导出为训练数据。gym 可作为奖励函数接入 verl、TRL、OpenRLHF、Axolotl，支持 Harbor 任务格式互导。许可为 PolyForm Noncommercial，商业用途需商业授权。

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

- QA gate 在训练前校验 grader：参考解答通过、空/作弊/破损答案零分
- 模型与 agent 在隔离沙箱运行，grader 与模型代码分离
- 逐步记录 trace（含 provenance、token 用量、成本、判定），支持 JSONL/Parquet/ATIF 导出
- gym 作为奖励函数接入 verl/TRL/OpenRLHF/Axolotl，支持 Harbor 任务导入导出

## 适用场景

- 为自己的任务构建带可验证奖励的 RL 训练环境
- 训练前排查 grader 的漏洞与 shortcut
- 记录并导出模型/agent 运行轨迹作训练与评估数据
- 评估模型在各 gym 上的得分率与奖励方差

## 场景标签

`强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: DeepGym is a Python library and command-line tool for teams that build reinforcement
> L26: - Exports traces for training and evaluation, and provides gyms as reward functions for
> L159: A gym's grader is also its reward. DeepGym hands it to [verl][verl], [TRL][trl],

## 星数曲线

```mermaid
xychart-beta
    title "DeepGym/deepgym 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-19"]
    y-axis "stars" 16 --> 89
    line [22, 76, 82, 83, 82, 82]
```

2026-11-20 22 → 2026-12-19 82（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `04e0077d2df3` · [字段定义](../../DATASET.md)*
