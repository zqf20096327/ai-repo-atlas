# ls1intum/Artemis

⭐ 842 · Java · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ls1intum/Artemis) · [官网](https://docs.artemis.tum.de) · 组织维护

**供大学部署的交互式学习平台，提供自动评分与个别反馈**

Artemis 是开源的交互式学习平台，支持编程、建模、测验、文本、文件上传等练习类型，内置版本控制与持续集成，编程提交自动构建、测试与评分，考试模式含变体题目与查重。面向大学与学校，各机构可自托管运行。AI 部分（Iris 虚拟导师、Athena 反馈建议、Hyperion 练习编写）为可选服务，需通过配置开启，教师保留最终评定责任。生产部署由服务端、PostgreSQL 数据库与构建代理组成，提供 Ansible 自动化方案。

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

- 编程练习自动构建、测试与评分，内置 LocalVC 与 LocalCI，无需外部版本控制或 CI 系统
- 支持 20 种语言模板，任何可在构建容器中运行的语言均可添加
- Iris/Athena/Hyperion AI 服务为可选、由配置门控
- 提供在线考试模式：逐生变体、测试运行、查重与学生评审

## 适用场景

- 大学在大规模编程课程中提供自动评分与个别反馈
- 组织带查重与逐生变体的在线考试
- 通过能力与学习路径做自适应学习
- 通过 LTI 集成到 Moodle 等已有 LMS

## 场景标签

 · 领域:教育技术

## 证据(README 行号)

> L34: - **Responsible AI support.** Iris, Athena, and Hyperion are optional, configuration-gated
> L106: Artemis integrates with the EduTelligence suite of
> L109: **Hyperion** is Artemis-native AI-assisted exercise authoring built on Spring AI. All of them are

## 星数曲线

```mermaid
xychart-beta
    title "ls1intum/Artemis 星数(近 19 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 819 --> 844
    line [824, 821, 828, 831, 832, 831, 832, 833, 834, 835, 836, 838, 837, 838, 840, 839, 841, 842, 842]
```

2026-11-02 824 → 2026-12-05 842（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e09cf1b8620a` · [字段定义](../../DATASET.md)*
