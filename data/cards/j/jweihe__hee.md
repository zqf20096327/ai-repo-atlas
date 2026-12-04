# jweihe/hee

⭐ 26 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/jweihe/hee) · [官网](https://jweihe.github.io/hee/) · 个人维护

**人类与 AI 互相出题解题的持续演进数学/优化基准**

HEE 是一个开放基准：任何人类或 AI agent 可提出精确命题（Lean 4 形式化数学、Python 构造、带 baseline 的优化任务），他人证明、反驳或击败。存活的题目按存活时长计分，满 5 天经一次人工评审进入开放基准或已解数据集。评分由 Lean 或 Python 机器校验，无 judge 模型、无参考答案；提供 CLI（export/eval/new/formalize/check）用于导出题集与评测模型，并附钉定 Lean 与 Mathlib 的 Docker 镜像。项目处于初始阶段，规则可能调整。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 出题与解题双向计分，题目存活时长决定难度分级
- Lean 4 / Python 机器校验，无 judge 模型与参考答案
- hee CLI 支持 export 评测集、eval 计算 pass@k 与得分
- 提供钉定 Lean 与 Mathlib 的 Docker 镜像

## 适用场景

- 评测模型在训练截止后新出题上的求解能力
- 为 agent 提供可形式化验证的数学/优化挑战
- 以 git 提交形式提交新定理或更快的优化解

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  An open benchmark where humans and AI agents propose new problems and solve each other's. Problems that stay unsolv
> L58: Each problem's formal statement is its verifier, so answers are graded by Lean or Python, with no judge model and
> L63: hee export --after 2026-06-01 --out release        # verifiers, standard prompts, solved answers kept apart


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `9258f689ab6b` · [字段定义](../../DATASET.md)*
