# ls1intum/Artemis

⭐ 847 · Java · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ls1intum/Artemis) · [官网](https://docs.artemis.tum.de) · 组织维护

**面向高校的自托管交互式学习平台，提供自动反馈与评估**

面向高校与学校的开源教学平台：支持编程、建模、测验、文本、文件上传五类练习的自动与人工评估，内置版本控制与持续集成（LocalVC/LocalCI），提供考试模式、抄袭检测、自适应学习路径与学习分析。可选启用 Iris（LLM 虚拟导师）、Athena（反馈建议）、Hyperion（AI 辅助出题）等配置门控的 AI 集成。通过 Docker Compose、Ansible 或 Gradle 构建 WAR 部署，可接入 Moodle（LTI）。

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

- 编程提交自动构建、测试与分析，测验提交即时评估
- 内置版本控制与 CI，无需外部 VCS/CI 系统
- 可选 AI 集成：Iris 虚拟导师、Athena 反馈建议、Hyperion 辅助出题
- 20 种编程语言模板，任何可在构建容器运行的语言均可添加

## 适用场景

- 高校为编程课程提供规模化自动评分与反馈
- 组织在线考试并检测抄袭
- 将既有 LMS（如 Moodle）接入课程平台

## 场景标签

 · 领域:教育/学习管理

## 证据(README 行号)

> L5: Artemis is an open-source platform for interactive learning with individual feedback. It enables
> L34: - **Responsible AI support.** Iris, Athena, and Hyperion are optional, configuration-gated
> L190: Artemis is decomposed into an application client (Angular) and an application server (Spring Boot).

## 星数曲线

```mermaid
xychart-beta
    title "ls1intum/Artemis 星数(近 17 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 834 --> 849
    line [835, 836, 838, 837, 838, 840, 839, 841, 842, 843, 844, 845, 846, 847, 848, 847, 847]
```

2026-11-22 835 → 2026-12-21 847（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `adddae32ba7b` · [字段定义](../../DATASET.md)*
