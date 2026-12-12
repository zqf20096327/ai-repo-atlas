# ls1intum/Artemis

⭐ 844 · Java · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ls1intum/Artemis) · [官网](https://docs.artemis.tum.de) · 组织维护

**高校可自托管的交互式学习平台，提供自动反馈与评估**

面向高校的开源交互式学习平台，支持编程、建模、测验、文本和文件上传等练习类型，提交自动构建、测试与评估，内置版本控制（LocalVC）与持续集成（LocalCI），无需外部 VCS/CI。支持考试模式、查重、能力图谱与学习路径。AI 部分（Iris 导师、Athena 反馈建议、Hyperion 出题）为可选、按配置开启，教师保留评估决策权。架构为 Angular 客户端 + Spring Boot 服务端，数据存 PostgreSQL，MIT 许可，由慕尼黑工业大学发起维护。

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

- 编程提交自动构建、测试与静态代码分析，内置 LocalVC/LocalCI
- 20 种语言模板，可在构建容器中运行的语言均可添加
- 考试模式：逐生变体、试运行、查重与学生复审
- Iris/Athena/Hyperion 可选 AI 服务，配置门控

## 适用场景

- 高校为大规模编程课程提供自动评分与个别反馈
- 组织在线考试与练习变体、防抄袭
- 接入 Moodle 等已有 LMS（LTI）
- 学生获得提示式 AI 导学（Iris）

## 场景标签

 · 领域:教育/学习管理平台

## 证据(README 行号)

> L5: Artemis is an open-source platform for interactive learning with individual feedback. It enables
> L34: - **Responsible AI support.** Iris, Athena, and Hyperion are optional, configuration-gated
> L35:  integrations; instructors and tutors stay responsible for assessment decisions.

## 星数曲线

```mermaid
xychart-beta
    title "ls1intum/Artemis 星数(近 16 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 830 --> 845
    line [831, 832, 833, 834, 835, 836, 838, 837, 838, 840, 839, 841, 842, 843, 844, 844]
```

2026-11-13 831 → 2026-12-12 844（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `893fb2fa740b` · [字段定义](../../DATASET.md)*
