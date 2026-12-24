# ls1intum/Artemis

⭐ 849 · Java · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ls1intum/Artemis) · [官网](https://docs.artemis.tum.de) · 组织维护

**高校交互式教学平台：自动批改与个性化反馈**

Artemis 是一个开源交互式学习平台，供大学部署于自有基础设施，提供编程、建模、测验、文本、文件上传五类练习的自动与人工评估。编程提交自动构建、测试并分析；测验提交即评；文本与建模练习结合人工批改与反馈建议。内置版本控制（LocalVC）与持续集成（LocalCI），无需外部系统。Iris/Athena/Hyperion 等 AI 服务均为可选配置项，由讲师决定是否启用。支持在线考试、查重、学习路径分析与 Moodle/LTI 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编程练习自动构建、测试与基于测试用例的反馈，支持 20 种语言模板
- 内置 LocalVC 版本控制与 LocalCI 构建队列，无需外部 VCS/CI
- Iris（LLM 导师）、Athena（反馈建议）、Hyperion（AI 出题）可选且按配置启用
- 考试模式含逐生变体、试做、查重与结构化学生复议

## 适用场景

- 大学为大规模编程课程提供自动批改与个性化反馈
- 组织在线考试并进行查重与成绩申诉管理
- 接入现有 LMS（如 Moodle）补足作业评估能力
- 教学研究中分析学生Competencies与学习路径

## 场景标签

 · 领域:教育科技

## 证据(README 行号)

> L5: Artemis is an open-source platform for interactive learning with individual feedback. It enables
> L34: - **Responsible AI support.** Iris, Athena, and Hyperion are optional, configuration-gated
> L106: **Iris** is an LLM-based virtual tutor that guides students with hints and leading questions.

## 星数曲线

```mermaid
xychart-beta
    title "ls1intum/Artemis 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 836 --> 850
    line [838, 837, 838, 840, 839, 841, 842, 843, 844, 845, 846, 847, 848, 847, 848, 849]
```

2026-11-25 838 → 2026-12-24 849（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fddebeb7b216` · [字段定义](../../DATASET.md)*
