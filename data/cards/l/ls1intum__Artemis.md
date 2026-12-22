# ls1intum/Artemis

⭐ 847 · Java · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ls1intum/Artemis) · [官网](https://docs.artemis.tum.de) · 组织维护

**高校自托管交互式学习平台：自动反馈与作业测评**

面向高校的 MIT 许可开源教学平台，支持编程、建模、测验、文本、文件上传五类练习的自动与人工测评，内置版本控制（LocalVC）、持续集成（LocalCI）、查重、考试模式与自适应学习路径。AI 部分为可选配置门控的集成：Iris（LLM 虚拟导师）、Athena（反馈建议）、Hyperion（AI 辅助出题），教师保留测评决定权。机构可自托管或由 TUM 团队托管实例。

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

- 编程练习自动构建、测试与静态代码分析，模板覆盖 20 种语言
- 内置 LocalVC/LocalCI，无需外部版本控制或 CI 系统
- Iris/Athena/Hyperion 为可选、配置门控的 AI 集成
- 提供 Docker Compose、Ansible、Helm/Kubernetes 部署方式

## 适用场景

- 高校大规模开设带自动反馈的编程课程
- 组织带变体题目与查重的在线考试
- 接入 Moodle 等 LMS 或配套移动端使用
- 作为教育研究平台开展教学实验

## 场景标签

 · 领域:教育技术

## 证据(README 行号)

> L34: - **Responsible AI support.** Iris, Athena, and Hyperion are optional, configuration-gated
> L106: **Iris** is an LLM-based virtual tutor that guides students with hints and leading questions.

## 星数曲线

```mermaid
xychart-beta
    title "ls1intum/Artemis 星数(近 16 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 835 --> 849
    line [836, 838, 837, 838, 840, 839, 841, 842, 843, 844, 845, 846, 847, 848, 847, 847]
```

2026-11-23 836 → 2026-12-22 847（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6a142bd09c0a` · [字段定义](../../DATASET.md)*
