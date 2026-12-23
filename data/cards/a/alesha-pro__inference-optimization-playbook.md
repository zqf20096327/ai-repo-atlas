# alesha-pro/inference-optimization-playbook

⭐ 204 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/alesha-pro/inference-optimization-playbook) · 个人维护

**消费级 GPU 上 MoE 大模型推理调优的实验记录手册**

作者发布的本地推理调优现场笔记：围绕 8 个模型案例记录了 148 条已测试假设，每条含结论、测量数据与测试条件，同时收录负结果。测量基于 1-4 张 RTX 3090，场景覆盖专家卸载到 RAM 与模型装进 VRAM，涉及 llama.cpp、vLLM、exllamav3 fork 等引擎。仓库根目录即一个 skill 目录（SKILL.md + 2 个标准库 Python 脚本），可 git clone 到 agent 技能目录，由 agent 用标签过滤 ledger 并运行路由估算脚本。测量多为单请求场景，官方建议用引擎自带基准复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 148 条已测试假设按机制分 15 章组织，含正负结果与测量条件
- 以 SKILL.md 形式供编码 agent 检索（grep 标签过滤 ledger）
- 附 route_sim.py 等标准库 Python 估算工具
- 每章末尾给出在其他模型上复现该机制的实验步骤

## 适用场景

- 我的 2 卡环境下专家多数在 RAM，想查找优先排查项
- 给引擎加 drafter 前，查这个思路是否已被试过、效果如何
- 规划新 MoE 模型在 24GB 显存 + 大内存机器上的部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: My field notebook for tuning LLM inference on consumer GPUs. The ledger covers 148 tested hypotheses across 8 model 
> L57: The repo root is a skill directory: `SKILL.md`, plain markdown and 2 standard-library Python scripts.

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/inference-optimization-playbook 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 65 --> 216
    line [77, 84, 92, 109, 115, 124, 129, 138, 142, 148, 153, 155, 157, 161, 188, 190, 191, 192, 195, 198, 199, 200, 201, 202, 204, 204]
```

2026-11-24 77 → 2026-12-23 204（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a55bd8c8533f` · [字段定义](../../DATASET.md)*
