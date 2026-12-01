# ls1intum/Artemis

⭐ 839 · Java · MIT · 推送 2026-11-29 · [GitHub](https://github.com/ls1intum/Artemis) · [官网](https://docs.artemis.tum.de) · 组织维护

**高校可自托管的编程交互学习平台，提供自动反馈与测评**

面向高校的交互式学习平台：支持编程、建模（UML）、测验、文本、文件上传等练习类型，提交自动构建、测试与分析并生成反馈；内置版本控制（LocalVC）与持续集成（LocalCI），含考试模式、查重、能力地图与学习路径等自适应功能。AI 能力（Iris 虚拟导师、Athena 反馈建议、Hyperion 练习创作）为可选、由配置门控。架构为 Angular 客户端 + Spring Boot 服务端，数据存 PostgreSQL，通过 Docker Compose/Ansible/Helm 部署，亦可由 TUM 团队托管。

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

- 编程练习自动构建、测试与基于测试用例的反馈，模板覆盖 20 种语言
- 内置 LocalVC 与 LocalCI，无需外部版本控制或 CI 系统
- 考试模式含按学生的练习变体、试运行与抄袭检测（JPlag）
- Iris/Athena/Hyperion 等 AI 服务为可选集成，配置门控

## 适用场景

- 高校为大规模编程课程提供自动评分与个性化反馈
- 组织带变体题目与查重的在线考试
- 接入 Moodle 等 LMS（通过 LTI）并自托管运营
- 为学生提供可选的 LLM 虚拟导师与反馈建议

## 场景标签

 · 领域:教育技术

## 证据(README 行号)

> L34: - **Responsible AI support.** Iris, Athena, and Hyperion are optional, configuration-gated
> L105: Artemis integrates with the EduTelligence suite of
> L190: Artemis is decomposed into an application client (Angular) and an application server (Spring Boot).

## 星数曲线

```mermaid
xychart-beta
    title "ls1intum/Artemis 星数(近 19 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 820 --> 841
    line [822, 823, 824, 821, 828, 831, 832, 831, 832, 833, 834, 835, 836, 838, 837, 838, 840, 839, 839]
```

2026-10-29 822 → 2026-12-01 839（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `fd11be54c91e` · [字段定义](../../DATASET.md)*
