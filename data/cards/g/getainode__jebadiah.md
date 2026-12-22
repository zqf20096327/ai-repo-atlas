# getainode/jebadiah

⭐ 10 · Python · Apache-2.0 · 推送 2026-10-22 · [GitHub](https://github.com/getainode/jebadiah) · [官网](https://Jebadiah.ai) · 组织维护

**开放 System One 决策模型：输出校准概率供代码消费**

Jebadiah 是开源决策模型，对结构化 state 回答类型化问题（choice/noul/score），经单次前向从标签 logits 读取结果，返回校准概率而非生成文本。仓库包含训练器、评估器、数据构建脚本、每次运行的配置与结果记录，权重发布在 Hugging Face；基于 Qwen3.5/3.8 系列用 LoRA（rank 16）训练，提供每类问题的温度校准，并在 20 个测试集上报告准确率、Brier、ECE、翻转率与延迟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种问题类型：choice 多选、noul 真假判断、score 有序评分，均输出概率
- 从单个标签 token logits 读取答案，无生成、无解析、无拒答路径
- 按问题类型拟合温度校准，发布温度配置随权重提供
- 每个运行的配置与结果记录随仓库公开，含未发布运行

## 适用场景

- 工单自动分派等程序化决策场景
- 对告警/回复做严重度或相关性打分并按概率分级处理
- 复现训练与评估流程或审计运行记录

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Jebadiah (Jeb for short) is an open decision model. It answers small typed questions about a piece of structured
> L24: it must be cheap enough to run on every event. Jebadiah reads its answer from the logits of single label tokens at
> L64: - **Evaluation.** `train/eval_jebadiah.py` scores 20 test sets with repeats and option-order shuffles, and records

## 星数曲线

```mermaid
xychart-beta
    title "getainode/jebadiah 星数(近 6 点)"
    x-axis ["2026-10-18", "2026-10-19", "2026-10-25", "2026-11-08", "2026-12-14", "2026-12-22"]
    y-axis "stars" 7 --> 11
    line [8, 9, 10, 9, 10, 10]
```

2026-10-18 8 → 2026-12-22 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 low · 依据 README sha `37aa629f5616` · [字段定义](../../DATASET.md)*
