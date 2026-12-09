# znxzsy/AlignLedger

⭐ 100 · Python · MIT · 推送 2026-10-29 · [GitHub](https://github.com/znxzsy/AlignLedger) · 个人维护 · 中文 README

**为 RSI/RLHF 研究提供可审计人工反馈与数据治理的标注平台**

以 Python 标准库 + SQLite 实现的人工反馈与数据治理层：将模型输出、人工修正与二次裁决转为可追溯记录，支持初标、复核、终审三阶段分离，写操作带版本与幂等键防止覆盖与重复写入，最终产出带 manifest、SHA256 与完成标记的冻结数据集候选，用于下游 SFT、RLHF、DPO/KTO 准备与多模态评估。无前端构建步骤，一条命令启动本地演示并生成合成数据；提供数据导入器校验结构与哈希源文件。冻结导出仅为候选，需下游验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条写入携带版本与幂等键，二次复核不覆盖原标注
- 冻结导出附带 manifest、SHA256 与 FROZEN_OK 完成标记
- 基于邀请的身份绑定与标注者/复核者归因，提供工作量与准确率报表
- 导入器拒绝不安全本地图片路径并校验记录结构

## 适用场景

- 多人协作标注 LLM 输出并处理浏览器覆盖、重复写入等冲突
- 为 DPO/KTO 训练准备经复核与终审的数据集候选
- 追踪标签修改历史以满足问责要求

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L10: **AlignLedger is the human-feedback and data-governance layer for RSI research and iterative model development.** I
> L14: ## Role in the RSI workflow
> L16: Here, RSI means recursive self-improvement: evidence from one iteration informs the next. AlignLedger prepares revi

## 星数曲线

```mermaid
xychart-beta
    title "znxzsy/AlignLedger 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 99 --> 101
    line [100, 100]
```

2026-11-10 100 → 2026-12-09 100（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a17185abca0a` · [字段定义](../../DATASET.md)*
