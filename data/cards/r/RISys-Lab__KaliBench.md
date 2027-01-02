# RISys-Lab/KaliBench

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/RISys-Lab/KaliBench) · [官网](https://risys-lab.github.io/KaliBench/) · 组织维护

**面向安全研究的 Kali Linux 命令转换基准与模型发布**

Kali Linux 自然语言到命令翻译的细粒度基准：包含 8,504 条已验证查询-命令对，覆盖 1,642 个子工具、23 个工具维度。同时发布 RedSage-K 系列模型（基于 RedSage-Qwen3-8B-Ins 的 SFT 与 GRPO 变体）及可复现的 SFT 与 GRPO/RLVR 训练管线，采用免运行时可验证奖励，评估分 unrestricted/restricted/hinted 三种设置。数据与模型托管于 Hugging Face。面向安全领域模型评测与训练研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8,504 条验证查询-命令对，覆盖 1,642 个子工具与 23 个工具维度
- 发布 RedSage-K 三种训练变体（SFT/GRPO/SFT-GRPO）与可复现训练管线
- 免运行时可验证奖励（RLVR）评估方式
- unrestricted/restricted/hinted 三种基准评估设置

## 适用场景

- 评测模型在 Kali Linux 安全工具命令生成上的表现
- 用 SFT 或 GRPO/RLVR 管线复现训练安全命令模型
- 下载基准数据并按 schema 构建或检查数据格式

## 场景标签

`模型评测` `强化学习` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L34: KaliBench evaluates natural-language-to-command translation on Kali Linux, with **8,504 verified query-command pair
> L36: We release RedSage-K models and reproducible training pipelines for supervised fine-tuning (SFT) and reinforcement 

## 星数曲线

```mermaid
xychart-beta
    title "RISys-Lab/KaliBench 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0cbc51aa3cd9` · [字段定义](../../DATASET.md)*
