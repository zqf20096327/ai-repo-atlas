# DeepGym/deepgym

⭐ 82 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/DeepGym/deepgym) · [官网](https://deepgym.io) · 组织维护

**为 RL 训练团队与研究者的可验证奖励环境库**

Python 库，用于构建带可验证奖励的 RL 环境并记录 agent 轨迹。关键机制包括：QA 门（用空答案与 reward-hacking 答案攻击环境，得分即失败）、答案与验证器隔离运行（独立进程、无网络）、基础设施故障不计分（无 verdict 而非 0）。内置 38 个环境与多基准导入，支持 Docker/Daytona/Modal/E2B 沙箱，提供 verl、TRL、OpenRLHF、Axolotl、lm-eval 集成与本地 Web UI。许可为 PolyForm Noncommercial。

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

- QA 门攻击环境：空答案、stub 或 reward-hack 答案得分则环境判失败
- 答案在独立无网络进程运行，不能读取期望输出或篡改验证器
- 基础设施故障返回无 verdict，训练集成将其排除在外
- 轨迹记录含 provenance、token 用量与成本，导出 JSONL/Parquet/ATIF

## 适用场景

- 为 GRPO 等 RL 训练构建通过 QA 检查的奖励环境
- 将 Claude Code/Codex 等 agent 的多轮任务轨迹导出为训练数据
- 对比 base 模型与 checkpoint 的 pass@k 并做显著性检验
- 标注 LLM judge 与专家评审的一致性后再用于训练奖励

## 场景标签

`强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: DeepGym is a Python library for teams that build gyms and trace datasets, and for
> L73: |A QA gate|Before you train, `deepgym qa` attacks each environment with answers that should earn nothing: empty, st
> L227: |Training and eval|[verl][verl] (reward function and agent loops), [TRL][trl], [OpenRLHF][openrlhf], [Axolotl][axo

## 星数曲线

```mermaid
xychart-beta
    title "DeepGym/deepgym 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-17"]
    y-axis "stars" 16 --> 89
    line [25, 22, 76, 82, 83, 82, 82]
```

2026-11-18 25 → 2026-12-17 82（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7f912af8e056` · [字段定义](../../DATASET.md)*
