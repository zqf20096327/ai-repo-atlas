# Isaac-Kwon/lawlean

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Isaac-Kwon/lawlean) · [官网](http://lawlean.isaack.dev/) · 个人维护

**将韩国法典语料形式化为 Lean 4 可验证图谱**

Lawlean 将韩国法律法规语料（legalize-kr：法律、行政规则、地方条例、判例及完整修订历史）转换为引用图谱、基于规则的分析、由 LLM 生成的中间表示以及 Lean 4 代码。目标是构建一个机器可验证且人类可读的法条关联网络；输出被明确界定为“审查候选”而非结论，法律裁量与解释可能使其成立。安装需 Python 3、git，仅 Lean 相关步骤需 Lean 4。代码以 Apache 2.0 许可发布，每个源文件带 SPDX 标识并通过脚本检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 法条语料转引用图谱与 Lean 4 代码
- LLM 生成的中间表示（sym/SPEC.md 符号 IR）
- 输出为审查候选而非法律结论，声明明确
- SPDX 许可标识逐文件检查脚本

## 适用场景

- 将韩国法条形式化为机器可验证的代码
- 分析法条间的引用与修订关系
- 对形式化结果进行人工法律审查

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L5: Lawlean turns Korean statutes (legalize-kr) into a reference graph, rule-based analyses, an LLM-produced intermediat
> L11: Python 3, git, and Lean 4 (only for the Lean steps). See QUICKSTART.md.

## 星数曲线

```mermaid
xychart-beta
    title "Isaac-Kwon/lawlean 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-21", "2026-12-29"]
    y-axis "stars" 10 --> 17
    line [11, 14, 15, 16, 16]
```

2026-12-12 11 → 2026-12-29 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a02923dafccf` · [字段定义](../../DATASET.md)*
