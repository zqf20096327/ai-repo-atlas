# Mukkandi-Sridhar/rattle-specgap

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Mukkandi-Sridhar/rattle-specgap) · 个人维护

**对 Anthropic Rattle/AnTT 的差分测试与规范缺口审计工具**

该仓库对 Anthropic 的形式化验证语言 Rattle 及其证明检查器 AnTT 做两项测试：KernelDiff 在 2,293 个核心 fixture 及 47,872 个变异程序上对比 fast kernel 与 proved kernel 的判定是否一致；SpecGap 对 Rattle 的语法规范做差分模糊测试，复现 3 个已知规范缺陷并报告 5 个同根源输入。附弱规范探针（Dafny 原型）。结果文件随仓库提交，提供脚本复现；未发现 soundness 缺陷，作者声明两 kernel 一致不等于正确。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- KernelDiff：47,872 个变异程序上 fast/proved kernel 判定差分为 0
- SpecGap 模糊测试命中全部 3 个已知语法规范缺陷
- 语法规范测试无需 32 GiB 的完整编译器构建，仅 AnTT 约 9 GiB/15 分钟
- 结果文件与复现脚本随仓库提交，无需构建即可核对数字

## 适用场景

- 复现 AnTT 双 kernel 的差分测试结果
- 研究 Rattle 语法规范与意图之间的缺口
- 评估弱规范（weak-spec）思路在 Dafny 上的可行性

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **Differential testing and spec-gap audit of Anthropic's Rattle language and its AnTT proof checker.**
> L18: Rattle is Anthropic's formally verified, Rust-like systems language, released on 17 December 2026 as a research pre

## 星数曲线

```mermaid
xychart-beta
    title "Mukkandi-Sridhar/rattle-specgap 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `7b4a6381f0fa` · [字段定义](../../DATASET.md)*
