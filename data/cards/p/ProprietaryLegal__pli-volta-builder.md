# ProprietaryLegal/pli-volta-builder

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ProprietaryLegal/pli-volta-builder) · [官网](https://proprietarylegal.com/labs.html) · 组织维护

**让 Agent 在旧 NVIDIA V100 卡上部署并加速大模型的技能包**

面向 Claude Code 与 Codex 的 agent skill：把方法、工具与脚本打包，指导 Agent 完成「在旧 NVIDIA 卡（首选 Tesla V100）上放一个 LLM 并优化速度」的全流程——模型拆分与首启、可失败的测试、Volta 内核、多 builder 并行的八阶段 staged campaign、统一基准测试与发布页面。源自 PLI Labs 在 8/12 张 V100 上运行 DeepSeek-V4.1-Flash 的实践。脚本需 Linux、Python 3.10+ 与 bash；未确认权限前不动硬件设置、不停他人服务器、不发布、不花钱。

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

- 八阶段 staged campaign：逐项在单卡上证明优化后合并统一启动
- cards.py 作为多程序共享 GPU 的统一入口：排队、温度监控、测速互斥
- 每个工具自带无需 GPU 的测试（install.sh --test 约三分钟）
- 提供 walkthrough 脚本，无卡情况下半分钟演示全流程

## 适用场景

- 手头有 1-12 张 V100，想在上面跑更大的本地模型
- 想让 AI Agent 自动寻找并验证推理优化点
- 多程序共享一批 GPU 时需要排队与互斥调度
- 把优化后的模型连同模型卡一起发布到 Hugging Face

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L3: **An agent skill that puts a large language model on old NVIDIA cards and then makes it fast.** You own the cards; a
> L50: needs it, and scripts. The scripts need Linux, Python 3.10 or later and bash. Four things need git too, and say so 
> L121: ## The tools without an agent

## 星数曲线

```mermaid
xychart-beta
    title "ProprietaryLegal/pli-volta-builder 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `65da11c4dcc5` · [字段定义](../../DATASET.md)*
